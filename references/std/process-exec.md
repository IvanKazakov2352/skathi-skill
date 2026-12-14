# Process.exec()

> Runs a program sk.config.json allows to its end and answers with its exit code and its output as text.

Source: https://skathi.land/std/process-exec/

- Kind: Function (skathi:process)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There the output, the exit and the stdin writes of a child reach the worker that started it, and its children are killed when the worker ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { Process } from "skathi:process";

static Process.exec(program: string, args?: string[], options?: ExecOptions): Promise<ExecResult>

interface ExecOptions extends SpawnOptions {
  timeout?: number     // milliseconds; 0 or left out: none
  maxBuffer?: number   // bytes of stdout and of stderr each; default 1 MiB
}

interface ExecResult {
  code: number | null      // null when the process was killed
  signal: string | null    // "SIGTERM", "SIGKILL", …
  stdout: string
  stderr: string
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `program` | `string` | As for [`Process.spawn()`](process-spawn.md). |
| `args` | `string[]` | As for [`Process.spawn()`](process-spawn.md). |
| `options` | `ExecOptions` | As for `Process.spawn()`, with `timeout` and `maxBuffer`. Its stdin is the null device: the program reads an end of input at once. |

Returns: A promise of `{ code, signal, stdout, stderr }`, the output decoded as UTF-8.

## Behavior

- A program starts only if sk.config.json lists it under [`"permissions.process"`](../sk-config.md#permissions), and only with the arguments its entry allows. The rule is the same under `sk dev`. An app embedded in another program starts what that program allows with `Builder::allow_process()` instead, and the `process` feature of the `skathi` crate must be on. Listing a program lets the app's code, and anything that runs in it, start that program with the user's rights: list only what the app needs, with the arguments it needs.
- The promise settles once the program has exited and both of its streams have ended. A program that exits with an error code still resolves: check `code`.
- On Windows the program's job ends when it exits, so a helper it left running is ended too and cannot hold the output open.
- A child does not outlive the app: when the app quits, every child gets SIGTERM and, half a second later, SIGKILL. A `Process` whose object is collected is killed too, so keep a reference (or one of its streams) while it runs. On Windows each child runs in a job object of its own, which also ends what it started; on Linux a child that loses the app is killed by the kernel even after a crash; on macOS nothing ends it after a crash.

## Examples

### Ask git for the state of a folder

sk.config.json: "permissions": { "process": [{ "name": "git", "path": { "windows": "C:/Program Files/Git/cmd/git.exe", "macos": "/usr/bin/git", "linux": "/usr/bin/git" }, "args": ["-C", { "pattern": "[^-].*" }, "status", "--porcelain"] }] }

```ts
import { Process } from "skathi:process";

const { code, stdout, stderr } = await Process.exec("git", ["-C", folder, "status", "--porcelain"], { timeout: 5000 });
if (code !== 0) throw new Error(stderr);
const changed = stdout.split("\n").filter(Boolean);
```

## Edge cases

- Every error of `Process.spawn()` rejects the promise instead of throwing.
- `TimeoutError`: `timeout` passed; the process was killed.
- `RangeError`: stdout or stderr passed `maxBuffer`; the process was killed.
- `AbortError`: `signal` aborted; the process was killed.

## Related

- [Process.spawn()](process-spawn.md)
- [Process](process.md)
