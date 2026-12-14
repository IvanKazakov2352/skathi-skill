# RetryPolicy

> Runs an async function again after it fails, waiting a `Backoff` delay between the attempts.

Source: https://skathi.land/std/retry-policy/

- Kind: Class (skathi:time)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { RetryPolicy } from "skathi:time";

class RetryPolicy {
  constructor(options: { attempts: number; backoff?: BackoffOptions; retryIf?: (error: unknown) => boolean; });
  /** Calls `run` with the attempt's number, from 1, and a signal to stop by. Rejects with the last
error when the attempts run out or `retryIf` says no, and with the signal's reason when it aborts. */
  run<T>(run: (attempt: number, signal: AbortSignal) => Promise<T>, signal?: AbortSignal): Promise<T>;
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options.attempts` | `number` | The most calls one `run()` makes, counting the first. An integer of 1 or more. |
| `options.backoff` (optional) | `BackoffOptions` | The delays between attempts. See [BackoffOptions](backoff-options.md). |
| `options.retryIf` (optional) | `(error: unknown) => boolean` | Called with the error of a failed attempt. Return `false` to stop retrying. Default: `every error is retried`. |

Returns: `run()` returns a promise of the value the function resolved with.

## Behavior

- `run(fn, signal?)` calls `fn(attempt, signal)` with attempts numbered from 1, until one succeeds. After each failure it waits a backoff delay.
- `run()` rejects with the last error when the attempts run out or `retryIf(error)` returns `false`.
- When the signal aborts before an attempt or during a wait, `run()` rejects with the signal's reason. When an attempt fails after the signal has aborted, `run()` rejects with that attempt's error and does not retry.
- The function gets the signal passed to `run()`. Without one it gets a signal that never aborts. Pass it on to `fetch()` so an abort also stops the attempt in progress.
- `backoff` takes the options of [Backoff](backoff.md). Every `run()` counts its own delays, so one policy can serve many calls at once.

## Examples

### Retry a request within a deadline

```ts
import { Deadline, RetryPolicy, Stopwatch, TimeSpan } from "skathi:time";

const policy = new RetryPolicy({ attempts: 4, backoff: { initial: 200 } });

export async function load(url: string): Promise<Response> {
  const deadline = Deadline.after(TimeSpan.parse("10s"));
  const watch = Stopwatch.startNew();
  const response = await policy.run((attempt, signal) => fetch(url, { signal }), deadline.signal);
  console.log("took", String(watch.elapsed));
  return response;
}
```

### Retry only some errors

```ts
import { RetryPolicy } from "skathi:time";

class HttpError extends Error {
  constructor(readonly status: number) {
    super("HTTP " + status);
  }
}

const policy = new RetryPolicy({
  attempts: 5,
  backoff: { initial: 250, max: 4_000 },
  retryIf: (error) => !(error instanceof HttpError) || error.status >= 500,
});

export function getJson(url: string, signal?: AbortSignal): Promise<unknown> {
  return policy.run(async (attempt, stop) => {
    const response = await fetch(url, { signal: stop });
    if (!response.ok) throw new HttpError(response.status);
    return (await response.json()) as unknown;
  }, signal);
}
```

### The attempt numbers

```ts
import { RetryPolicy } from "skathi:time";

const calls: number[] = [];
const policy = new RetryPolicy({ attempts: 3, backoff: { initial: 1, jitter: "none" } });

const result = await policy.run(async (attempt) => {
  calls.push(attempt);
  if (attempt < 3) throw new Error("again");
  return "done";
});

result; // "done"
calls; // [1, 2, 3]
```

## Edge cases

- The constructor throws a `RangeError` when `attempts` is not an integer of 1 or more.
- The constructor checks `backoff` and throws what `new Backoff()` throws for it: a `RangeError` for a bad `initial`, `max` or `factor`, a `TypeError` for an unknown `jitter`.
- With `attempts: 1` the function runs once and its error is the rejection.
- A signal that is already aborted rejects `run()` with its reason before the function is called.

## Related

- [Backoff](backoff.md)
- [BackoffOptions](backoff-options.md)
- [Deadline](deadline.md)
- [RateLimiter](rate-limiter.md)
