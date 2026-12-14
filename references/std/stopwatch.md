# Stopwatch

> Measures elapsed time on the operating system's monotonic clock.

Source: https://skathi.land/std/stopwatch/

- Kind: Class (skathi:time)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/time.rs)

## Syntax

```ts
import { Stopwatch } from "skathi:time";

export interface Stopwatch {
    readonly elapsed: TimeSpan;
    readonly running: boolean;
    start(): void;
    /** Keeps what has elapsed; `start()` goes on from there. */
    stop(): void;
    /** Stops and clears. */
    reset(): void;
    /** Clears and starts. */
    restart(): void;
}
new Stopwatch(): Stopwatch
/** A stopwatch that is already running. */
Stopwatch.startNew(): Stopwatch
```

## Behavior

- `new Stopwatch()` is stopped. `Stopwatch.startNew()` is already running.
- `stop()` keeps what has elapsed, and `start()` goes on from there. `reset()` stops and clears. `restart()` clears and starts.
- `elapsed` is a [TimeSpan](time-span.md). `running` says whether the stopwatch counts.
- It reads the OS's monotonic clock, so a change of the wall clock does not move it.
- `start()` on a running stopwatch and `stop()` on a stopped one do nothing.

## Examples

### Time an operation

An elapsed time of 1284 ms prints as `"1.284s"`.

```ts
import { Stopwatch } from "skathi:time";

export async function timed<T>(label: string, run: () => Promise<T>): Promise<T> {
  const watch = Stopwatch.startNew();
  try {
    return await run();
  } finally {
    console.log(label, "took", String(watch.elapsed));
  }
}
```

### Leave a pause out of the measurement

```ts
import { Stopwatch } from "skathi:time";

const active = new Stopwatch();

export function onFocus(): void {
  active.start();
}

export function onBlur(): void {
  active.stop();
}

export function activeSeconds(): number {
  return active.elapsed.totalSeconds;
}
```

## Related

- [TimeSpan](time-span.md)
- [Timer](timer.md)
- [Deadline](deadline.md)
