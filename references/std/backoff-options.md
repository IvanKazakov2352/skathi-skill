# BackoffOptions

> The options of a `Backoff`, also taken by `RetryPolicy` as its `backoff` option.

Source: https://skathi.land/std/backoff-options/

- Kind: Type (skathi:time)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { type BackoffOptions } from "skathi:time";

export interface BackoffOptions {
    /** The first delay, 100 ms by default. */
    initial?: number | TimeSpan;
    /** The cap, 30 s by default. */
    max?: number | TimeSpan;
    /** What each delay is multiplied by, 2 by default. */
    factor?: number;
    /** `"full"` (default) picks from 0 to the delay, `"equal"` from half of it, `"none"` returns it. */
    jitter?: "full" | "equal" | "none";
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `initial` (optional) | `number \| TimeSpan` | The first delay. Default: `100 ms`. |
| `max` (optional) | `number \| TimeSpan` | The cap on a delay. Default: `30 s`. |
| `factor` (optional) | `number` | What each delay is multiplied by to give the next one. Default: `2`. |
| `jitter` (optional) | `"full" \| "equal" \| "none"` | How the delay is randomized. Default: `"full"`. |

## Behavior

- A number for `initial` or `max` is a number of milliseconds.
- The computed delay is `initial × factor^attempt`, capped at `max`.
- `max` must not be below `initial`. An `initial` above 30 s needs a `max` as well, because the default `max` is 30 s.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `"full"` | Supported | 0.7.0 | A random delay from 0 to the computed delay. The default. |
| `"equal"` | Supported | 0.7.0 | A random delay from half of the computed delay to all of it. |
| `"none"` | Supported | 0.7.0 | The computed delay itself. |

## Examples

### One set of options for a Backoff and a RetryPolicy

```ts
import { Backoff, RetryPolicy, TimeSpan, type BackoffOptions } from "skathi:time";

const delays: BackoffOptions = {
  initial: 200,
  max: TimeSpan.fromSeconds(5),
  factor: 3,
  jitter: "equal",
};

export const reconnect = new Backoff(delays);
export const requests = new RetryPolicy({ attempts: 4, backoff: delays });
```

## Edge cases

- `new Backoff(options)` and `new RetryPolicy({ backoff: options })` both check the options and throw a `RangeError` when `initial` is negative, `max` is below `initial`, or `factor` is below 1 or not a number.
- An unknown `jitter` throws a `TypeError`.

## Related

- [Backoff](backoff.md)
- [RetryPolicy](retry-policy.md)
