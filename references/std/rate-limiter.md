# RateLimiter

> A token bucket that limits how often something runs: `tokens` are added every `per`, up to `burst`.

Source: https://skathi.land/std/rate-limiter/

- Kind: Class (skathi:time)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { RateLimiter } from "skathi:time";

class RateLimiter {
  constructor(options: { tokens: number; per: number | TimeSpan; burst?: number; });
  /** Whole tokens that can be taken now. */
  readonly available: number;
  /** Takes `count` tokens if they are there. */
  tryAcquire(count?: number): boolean;
  /** Resolves when `count` tokens are this caller's, in the order of the calls. Aborting `signal`
rejects with its reason and gives the tokens back. */
  acquire(count?: number, signal?: AbortSignal): Promise<void>;
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options.tokens` | `number` | The tokens added every `per`. Above 0. |
| `options.per` | `number \| TimeSpan` | The time in which `tokens` are added, in milliseconds or as a `TimeSpan`. Above 0. |
| `options.burst` (optional) | `number` | The most tokens that wait unused. At least 1. Default: `tokens`. |

## Behavior

- The bucket starts full, with `burst` tokens. Tokens are added continuously at the rate of `tokens` every `per`, not in one step at the end of each period.
- `tryAcquire(count?)` takes the tokens if they are there and says whether it did. It never waits. `count` is 1 by default.
- `acquire(count?, signal?)` resolves when the tokens are the caller's. Calls are served in the order they were made.
- Aborting the signal rejects `acquire()` with the signal's reason and gives the tokens back.
- `available` is the whole tokens that can be taken now. It is 0 while `acquire()` calls are waiting.
- The time is measured with `performance.now()`.

## Examples

### Send at most five requests a second

```ts
import { RateLimiter, TimeSpan } from "skathi:time";

const limiter = new RateLimiter({ tokens: 5, per: TimeSpan.fromSeconds(1) });

export async function send(url: string, body: string, signal?: AbortSignal): Promise<Response> {
  await limiter.acquire(1, signal);
  return fetch(url, { method: "POST", body, signal: signal ?? null });
}
```

### Drop what is over the limit

```ts
import { RateLimiter } from "skathi:time";

const limiter = new RateLimiter({ tokens: 2, per: 40 });

limiter.tryAcquire(); // true
limiter.tryAcquire(); // true
limiter.tryAcquire(); // false

export function report(message: string): void {
  if (limiter.tryAcquire()) console.warn(message);
}
```

## Edge cases

- The constructor throws a `RangeError` when `tokens` or `per` is not above 0, when `burst` is below 1, or when `per` is not a finite time.
- `acquire()` rejects with a `RangeError` when `count` is not above 0 or is above `burst`: such a call could never be served.
- `acquire()` with a signal that is already aborted rejects with its reason and takes no tokens.
- `tryAcquire()` with a `count` above `burst` always returns `false`.

## Related

- [TimeSpan](time-span.md)
- [RetryPolicy](retry-policy.md)
- [Deadline](deadline.md)
- [Timer](timer.md)
