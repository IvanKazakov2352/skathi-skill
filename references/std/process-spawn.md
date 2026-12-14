# Process.spawn()

> Starts a program sk.config.json allows and returns it at once, with its input and output as streams.

Source: https://skathi.land/std/process-spawn/

- Kind: Function (skathi:process)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There the output, the exit and the stdin writes of a child reach the worker that started it, and its children are killed when the worker ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { Process } from "skathi:process";

static Process.spawn(program: string, args?: string[], options?: SpawnOptions): Process

interface SpawnOptions {
  cwd?: string                     // absolute; default: the app's working folder
  env?: Record<string, string>     // set over the app's environment
  stdin?: "pipe" | "ignore"        // default "pipe"
  stdout?: "pipe" | "ignore"
  stderr?: "pipe" | "ignore"
  signal?: AbortSignal             // abort = kill()
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `program` | `string` | A name from `"permissions.process"`, or an absolute path that one of its entries resolves to. The path is compared as the file it is: links followed, `..` removed, and on Windows without regard to case, short names or trailing dots. |
| `args` | `string[]` | The arguments, as they reach the program. Default: none. |
| `options` | `SpawnOptions` | `env` cannot set PATH, PATHEXT, COMSPEC, SystemRoot, windir, `LD_*`, `DYLD_*` or the variables a shell reads at start (`BASH_ENV`, `ENV`, `IFS`, `BASH_FUNC_*`): they decide what the program loads before its own code. `"ignore"` connects the stream to the null device, and the property is `null`. |

Returns: A [`Process`](process.md).

## Behavior

- A program starts only if sk.config.json lists it under [`"permissions.process"`](../sk-config.md#permissions), and only with the arguments its entry allows. The rule is the same under `sk dev`. An app embedded in another program starts what that program allows with `Builder::allow_process()` instead, and the `process` feature of the `skathi` crate must be on. Listing a program lets the app's code, and anything that runs in it, start that program with the user's rights: list only what the app needs, with the arguments it needs.
- There is no shell, ever. The arguments reach the program as the list you give, byte for byte: quotes, spaces, `%VAR%`, `$(…)`, `&` and newlines mean nothing. On Windows only `.exe` files start: a `.bat` or `.cmd` file would run through `cmd.exe`, which parses its arguments again, so it is refused. Outside Windows a file must be an executable or a script that starts with `#!`.
- `"args"` of the entry decides what code may pass: left out, no arguments; a list, exactly that many, each equal to its string or matching its `{ "pattern" }` from start to end (`["status", { "pattern": "--porcelain(=v[12])?" }]`); `true`, any. With `true` the app's code chooses every argument, and many programs can be made to run other commands through theirs (`git -c core.sshCommand=…`, `ffmpeg` filters that write files). `sk check` warns about it (SK6004).
- `"$APP/bin/tool"` is a file in the app's folder that `sk build` copies beside the executable. `"$SYSTEM/where"` is in System32 on Windows, and in `/usr/bin`, `/bin`, `/usr/sbin` or `/sbin` elsewhere. `"$PATH/git"` is the first match on PATH when the program starts, which whoever controls PATH can change (SK6004). An absolute path is used as it is. On Windows `.exe` is added to a path without an extension, and PATH and `$SYSTEM` are searched for `.exe` files only, never the current folder.
- The child inherits the app's environment without Skathi's own `SK_*` variables, and inside an AppImage without the image's variables and folders; `env` is set over that.
- `stdout` and `stderr` hold up to 256 KiB that JS has not read. Then the host stops reading, the system's pipe fills, and the program waits on its next write until you read: a chatty program cannot fill the app's memory. A stream nobody reads stops the program the same way, so read it, cancel it, or start with `"ignore"`.
- A child does not outlive the app: when the app quits, every child gets SIGTERM and, half a second later, SIGKILL. A `Process` whose object is collected is killed too, so keep a reference (or one of its streams) while it runs. On Windows each child runs in a job object of its own, which also ends what it started; on Linux a child that loses the app is killed by the kernel even after a crash; on macOS nothing ends it after a crash.
- `sk check` compares a literal name with the config: a name that is not listed is the error SK6002, an import in an app that lists nothing is SK6001, a name that is not a literal is the warning SK6003, and a package in node_modules that imports `skathi:process` is the warning SK6005.
- `appShell.openPath()` still refuses executables without `allowExecutable`; it opens a file the way the desktop would and gives no output or exit code. `skathi:process` is for running a program you list and talking to it.

## Examples

### Read a program's output as it comes

sk.config.json: "permissions": { "process": [{ "name": "ffmpeg", "path": "$APP/bin/ffmpeg", "args": true }] }

```ts
import { Process } from "skathi:process";

const ffmpeg = Process.spawn("ffmpeg", ["-i", input, "-progress", "pipe:1", output]);
const decoder = new TextDecoder();
for await (const chunk of ffmpeg.stdout!) {
  for (const line of decoder.decode(chunk, { stream: true }).split("\n")) {
    if (line.startsWith("out_time_ms=")) progress.value = Number(line.slice(12)) / 1000;
  }
}
const code = await ffmpeg.exited;
```

### Write to its input

sk.config.json: "permissions": { "process": [{ "name": "sort", "path": "$SYSTEM/sort" }] }

```ts
import { Process } from "skathi:process";

const sort = Process.spawn("sort");
const writer = sort.stdin!.getWriter();
await writer.write(new TextEncoder().encode("pear\napple\nfig\n"));
await writer.close();
let sorted = "";
const decoder = new TextDecoder();
for await (const chunk of sort.stdout!) sorted += decoder.decode(chunk, { stream: true });
```

## Edge cases

- `NotAllowedError`: the program is not in `"permissions.process"`, the list is empty, the arguments do not fit its entry, the file is a batch file, or `env` sets a variable that is refused. The message names the entry to add or what does not fit.
- `NotFoundError`: the entry's file is not there, or `cwd` is not a folder.
- `QuotaExceededError`: 32 processes of the app are already running.
- `AbortError`: `signal` is already aborted.
- `NotSupportedError`: the host was built without the `process` feature. Hosts that `sk build` uses have it.
- `TypeError`: an argument that is not a string or has a NUL character, an `env` name with `=`, a relative `cwd`.
- `OperationError`: the system could not start the program; the message has its words.

## Types

### Stdio

```ts
// `skathi:process`: the programs sk.config.json lists under "permissions.process", started without a
// shell. The host checks the list, starts the program and owns its streams.
export type Stdio = "pipe" | "ignore";
```

## Related

- [Process](process.md)
- [Process.exec()](process-exec.md)
