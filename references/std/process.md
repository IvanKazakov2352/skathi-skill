# Process

> A started program: its pid, its input and output streams, a promise of its exit, and a way to end it.

Source: https://skathi.land/std/process/

- Kind: Class (skathi:process)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There the output, the exit and the stdin writes of a child reach the worker that started it, and its children are killed when the worker ends. [Workers](../guides/workers.md)

## Syntax

```ts
import { Process } from "skathi:process";

readonly process.pid: number
readonly process.stdin: WritableStream<Uint8Array> | null
readonly process.stdout: ReadableStream<Uint8Array> | null
readonly process.stderr: ReadableStream<Uint8Array> | null
readonly process.exited: Promise<number | null>
process.kill(signal?: "SIGTERM" | "SIGKILL"): void
```

## Behavior

- [`Process.spawn()`](process-spawn.md) makes it; there is nothing to construct.
- The streams are the web's `ReadableStream` and `WritableStream`: `for await`, `getReader()` and `pipeTo()` work. A stream is `null` when its option was `"ignore"`.
- `stdin` takes bytes (`Uint8Array`, any typed array or `ArrayBuffer`); pipe text through a `TextEncoderStream`. A write settles once the program has taken the bytes; closing the writer ends the program's input.
- `exited` resolves with the exit code, or with `null` when the process was killed.
- `kill()` ends the program and what it started, and does nothing once it has exited. On macOS and Linux it sends the signal to the program's process group; a program that started its own session escapes it. On Windows there are no signals: both end the job at once, and the process counts as killed by the signal you named.
- A child does not outlive the app: when the app quits, every child gets SIGTERM and, half a second later, SIGKILL. A `Process` whose object is collected is killed too, so keep a reference (or one of its streams) while it runs. On Windows each child runs in a job object of its own, which also ends what it started; on Linux a child that loses the app is killed by the kernel even after a crash; on macOS nothing ends it after a crash.

## Examples

### Stop a long run

```ts
import { Process } from "skathi:process";

const run = Process.spawn("render", ["--scene", scene], { stdout: "ignore" });
cancel.onclick = () => run.kill();
const code = await run.exited; // null when cancelled
```

## Related

- [Process.spawn()](process-spawn.md)
- [Process.exec()](process-exec.md)
