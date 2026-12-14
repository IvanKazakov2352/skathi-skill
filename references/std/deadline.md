# Deadline

> A point in time a chain of calls must finish by, with an `AbortSignal` and the time left.

Source: https://skathi.land/std/deadline/

- Kind: Class (skathi:time)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/time.rs)

## Syntax

```ts
import { Deadline } from "skathi:time";

export interface Deadline {
    /** Aborts with a `TimeoutError` when the deadline passes; pass it to `fetch` and the like. */
    readonly signal: AbortSignal;
    /** Milliseconds left, 0 once passed. */
    remaining(): number;
    expired(): boolean;
    /** Throws a `TimeoutError` `DOMException` once passed. */
    throwIfExpired(): void;
}
Deadline.after(time: number | TimeSpan): Deadline
```

## Behavior

- Wherever a time is taken, it is a number of milliseconds or a [TimeSpan](time-span.md).
- `signal` is an `AbortSignal` that aborts with a `TimeoutError` when the deadline passes. Pass it to `fetch()` and other calls that take a signal. Every read gives the same signal.
- `remaining()` is the milliseconds left, and 0 once the deadline has passed. `expired()` says whether it has passed.
- Unlike `AbortSignal.timeout()`, a deadline tells what is left, to hand the rest of the time to the next call.
- A deadline is made by `Deadline.after()`; the type has no public constructor. A time below 0 gives a deadline that has already passed.
- The deadline is kept on the OS's monotonic clock.

## Examples

### Share one time budget between two requests

```ts
import { Deadline, TimeSpan } from "skathi:time";

export async function loadProfile(id: string): Promise<{ user: unknown; avatar: Blob }> {
  const deadline = Deadline.after(TimeSpan.fromSeconds(10));

  const user: unknown = await (await fetch("https://api.example.com/users/" + id, { signal: deadline.signal })).json();
  deadline.throwIfExpired();

  console.log("Time left for the avatar:", deadline.remaining(), "ms");
  const avatar = await (await fetch("https://api.example.com/avatars/" + id, { signal: deadline.signal })).blob();
  return { user, avatar };
}
```

### What a passed deadline reports

```ts
import { Deadline, sleep } from "skathi:time";

const deadline = Deadline.after(40);
deadline.expired(); // false
deadline.signal.aborted; // false

await sleep(80);

deadline.expired(); // true
deadline.remaining(); // 0
deadline.signal.aborted; // true
deadline.signal.reason.name; // "TimeoutError"
```

## Edge cases

- `throwIfExpired()` throws a `DOMException` named `TimeoutError` once the deadline has passed. Before that it does nothing.
- `signal.reason` is a `DOMException` named `TimeoutError` once the deadline has passed.
- `Deadline.after()` throws a `RangeError` when the time is not a finite number or a `TimeSpan`, or when it is too far away to keep.

## Related

- [TimeSpan](time-span.md)
- [RetryPolicy](retry-policy.md)
- [RateLimiter](rate-limiter.md)
- [Stopwatch](stopwatch.md)
