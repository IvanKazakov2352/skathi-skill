# Backoff

> Gives growing delays for repeated attempts, with a cap and random jitter.

Source: https://skathi.land/std/backoff/

- Kind: Class (skathi:time)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/time.rs)

## Syntax

```ts
import { Backoff } from "skathi:time";

export interface Backoff {
    /** Attempts taken since the last `reset()`. */
    readonly attempt: number;
    /** The next delay in milliseconds. */
    next(): number;
    reset(): void;
}
new Backoff(options?: BackoffOptions): Backoff
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options` (optional) | `BackoffOptions` | The first delay, the cap, the factor and the jitter. See [BackoffOptions](backoff-options.md). |

## Behavior

- `next()` returns the next delay in milliseconds: `initial × factor^attempt`, capped at `max`. `attempt` is the number of `next()` calls since the last `reset()`.
- The defaults are 100 ms for `initial`, 30 s for `max` and 2 for `factor`.
- `jitter` is applied after the cap. `"full"` (the default) returns a random delay from 0 to that value, `"equal"` a random delay from half of it to all of it, and `"none"` returns the value itself. The random number comes from `Math.random()`.
- `reset()` starts over from `initial`.
- A `Backoff` only computes the delays. It does not wait. [RetryPolicy](retry-policy.md) waits them between attempts.

## Examples

### Delays without jitter

```ts
import { Backoff } from "skathi:time";

const backoff = new Backoff({ initial: 100, max: 350, jitter: "none" });

backoff.next(); // 100
backoff.next(); // 200
backoff.next(); // 350
backoff.attempt; // 3

backoff.reset();
backoff.next(); // 100
```

### Reconnect a WebSocket with growing delays

```ts
import { Backoff, TimeSpan } from "skathi:time";

const backoff = new Backoff({ initial: 500, max: TimeSpan.fromMinutes(1) });

export function connect(url: string, onMessage: (data: unknown) => void): void {
  const socket = new WebSocket(url);
  socket.addEventListener("open", () => backoff.reset());
  socket.addEventListener("message", (event) => onMessage(event.data));
  socket.addEventListener("close", () => {
    setTimeout(() => connect(url, onMessage), backoff.next());
  });
}
```

## Edge cases

- The constructor throws a `RangeError` when `initial` is negative, `max` is below `initial`, or `factor` is below 1 or not a number.
- The constructor throws a `RangeError` when `initial` or `max` is not a finite number or a `TimeSpan`.
- The constructor throws a `TypeError` when `jitter` is not `"full"`, `"equal"` or `"none"`.

## Related

- [BackoffOptions](backoff-options.md)
- [RetryPolicy](retry-policy.md)
- [TimeSpan](time-span.md)
