# sleep()

> Waits for a time or until a date, and stops waiting when a signal aborts.

Source: https://skathi.land/std/sleep/

- Kind: Function (skathi:time)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { sleep } from "skathi:time";

sleep(time: number | TimeSpan | Date, options?: { signal?: AbortSignal; }): Promise<void>
```

| Parameter | Type | Description |
| --- | --- | --- |
| `time` | `number \| TimeSpan \| Date` | How long to wait, in milliseconds or as a `TimeSpan`, 0 or more; or a `Date` to wait until. A date that has passed resolves at once. |
| `options.signal` (optional) | `AbortSignal` | Stops the wait: the promise rejects with the signal's reason. |

Returns: A promise that resolves with `undefined` once the time has passed.

## Behavior

- `Bun.sleep(ms)` and `Bun.sleep(date)` become `sleep(ms)` and `sleep(date)`; a negative number is a `RangeError` here. From Node's `setTimeout` in `timers/promises`, `setTimeout(ms, undefined, { signal })` becomes `sleep(ms, { signal })`; there is no value to resolve with, and an abort rejects with `signal.reason` itself, where Node rejects with an `AbortError` whose `cause` is the reason.
- A `Date` is turned into a wait when `sleep()` is called. Moving the system clock after that does not move the end of the wait.
- Aborting the signal rejects the promise with `signal.reason` and clears the timer. A signal that has already aborted rejects at once, and no timer is started.
- `sleep()` runs on the host's event loop, not on frames, so it resolves in a hidden window, where `requestAnimationFrame()` does not.
- A `Deadline`'s `signal` works as the signal: the wait ends at the deadline at the latest.

## Examples

### Poll until something is ready

```ts
import { sleep, TimeSpan } from "skathi:time";

export async function waitForFile(exists: () => Promise<boolean>, signal: AbortSignal): Promise<void> {
  while (!(await exists())) await sleep(TimeSpan.fromSeconds(1), { signal });
}
```

### Stop waiting at a deadline

```ts
import { Deadline, sleep } from "skathi:time";

const deadline = Deadline.after(5_000);
try {
  await sleep(60_000, { signal: deadline.signal });
} catch (error) {
  console.log((error as DOMException).name); // "TimeoutError"
}
```

## Edge cases

- The promise rejects with a `RangeError` when the time is negative or not a finite number or a `TimeSpan`, or when the `Date` is not valid.
- An abort after the time has passed changes nothing: the promise has already resolved.

## Related

- [Timer](timer.md)
- [Deadline](deadline.md)
- [TimeSpan](time-span.md)
- [RetryPolicy](retry-policy.md)
