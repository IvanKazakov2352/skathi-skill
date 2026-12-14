# TimeSpan

> A length of time held as one number of milliseconds, which compares with `<` and adds up.

Source: https://skathi.land/std/time-span/

- Kind: Class (skathi:time)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/time.rs)

## Syntax

```ts
import { TimeSpan } from "skathi:time";

// `skathi:time`: durations, stopwatches, deadlines, backoff, rate limits, retries and timers.
// The host installs `TimeSpan`, `Stopwatch`, `Backoff` and `Deadline`. The other classes schedule
// promises, timers and callbacks into the app on its event loop.
export interface TimeSpan {
    readonly totalMilliseconds: number;
    readonly totalSeconds: number;
    add(other: TimeSpan | number): TimeSpan;
    subtract(other: TimeSpan | number): TimeSpan;
    /** Days, hours, minutes, seconds and whole milliseconds as a `Temporal.Duration`. */
    toDuration(): Temporal.Duration;
    /**
     * Without a locale, the form `parse` reads: `"1h30m"`, `"250ms"`. With one, the words of that
     * language by `Intl.DurationFormat`: `"1 hr, 30 min"`.
     */
    toString(locale?: string | string[]): string;
    valueOf(): number;
    toJSON(): number;
}
TimeSpan.fromMilliseconds(ms: number): TimeSpan
TimeSpan.fromSeconds(seconds: number): TimeSpan
TimeSpan.fromMinutes(minutes: number): TimeSpan
TimeSpan.fromHours(hours: number): TimeSpan
TimeSpan.fromDays(days: number): TimeSpan
/** `"1h30m"`, `"1.5s"`, `"250ms"`, `"2d 4h"`, or an ISO 8601 duration of weeks, days and time
(`"P1DT2H"`). Throws a `SyntaxError`; years and months are refused, having no fixed length. */
TimeSpan.parse(text: string): TimeSpan
```

## Behavior

- A `Temporal.Duration` keeps separate fields and cannot be compared without a reference date. A `TimeSpan` is one number, so it compares with `<` and adds up.
- A span is made by the static methods; the type has no public constructor. A span is immutable: `add()` and `subtract()` return a new span. A number passed to them is a number of milliseconds.
- `parse()` reads a list of numbers with units: `"1h30m"`, `"1.5s"`, `"250ms"`, `"2d 4h"`. The units are `d`, `h`, `m`, `s` and `ms`, in either case. Spaces are allowed, a number may have a fraction, and a leading `-` makes the span negative.
- `parse()` also reads an ISO 8601 duration of weeks, days and time: `"P1DT2H"`, `"PT1H30M"`, `"P2W"`.
- `toString()` without a locale writes the form `parse()` reads: `"1h30m"`, `"1m1.001s"`. A span under one second is written in milliseconds (`"250ms"`), and a span of zero is `"0s"`.
- `toString(locale)` writes the words of that language with `Intl.DurationFormat` in its short style: `"1 hr, 30 min"`. With [`"intl": "invariant"`](../sk-config.md#intl) in sk.config.json, `Intl` answers from the root locale, whatever locale is asked for.
- `toDuration()` gives a `Temporal.Duration` of days, hours, minutes, seconds and whole milliseconds. The span is rounded to a whole millisecond first. Every field of a negative span is negative.
- `valueOf()` and `toJSON()` return milliseconds, so `+span`, `a < b` and `JSON.stringify(span)` work on a span.

## Examples

### Parse, add and compare

```ts
import { TimeSpan } from "skathi:time";

const span = TimeSpan.parse("1h30m").add(TimeSpan.fromSeconds(30));

span.totalMilliseconds; // 5430000
span.totalSeconds; // 5430
String(span); // "1h30m30s"
JSON.stringify({ span }); // '{"span":5430000}'
String(span.toDuration()); // "PT1H30M30S"

TimeSpan.parse("P1DT0.5S").totalMilliseconds; // 86400500
TimeSpan.fromMinutes(1) < TimeSpan.fromHours(1); // true
```

### Read a timeout from a settings file

```ts
import { Deadline, TimeSpan } from "skathi:time";

export function deadlineFor(setting: string | undefined): Deadline {
  let timeout = TimeSpan.fromSeconds(10);
  try {
    if (setting !== undefined) timeout = TimeSpan.parse(setting);
  } catch (error) {
    console.warn("The timeout setting is not a duration:", error);
  }
  return Deadline.after(timeout);
}
```

## Edge cases

- `TimeSpan.parse()` throws a `SyntaxError` for text it cannot read: empty text, a number without a unit (`"90"`), or an unknown unit.
- `TimeSpan.parse()` throws a `SyntaxError` for years and months (`"P1M"`), which have no fixed length. It throws a `TypeError` when the argument is not a string.
- `fromMilliseconds()`, `fromSeconds()`, `fromMinutes()`, `fromHours()` and `fromDays()` throw a `RangeError` when the value is not a finite number.
- `add()` and `subtract()` throw a `RangeError` when the other value is not a finite number or a `TimeSpan`.

## Related

- [Stopwatch](stopwatch.md)
- [Deadline](deadline.md)
- [Timer](timer.md)
- [Frequency](frequency.md)
