# Frequency

> A frequency in hertz, with the time one cycle takes.

Source: https://skathi.land/std/frequency/

- Kind: Class (skathi:units)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/units.rs)

## Syntax

```ts
import { Frequency } from "skathi:units";

export interface Frequency {
    readonly hz: number;
    /** The time one cycle takes. */
    readonly period: TimeSpan;
    /** `"60 Hz"`, `"44.1 kHz"`. */
    toString(): string;
    valueOf(): number;
}
Frequency.hz(value: number): Frequency
Frequency.fromPeriod(period: TimeSpan | number): Frequency
```

## Behavior

- A frequency is made by `Frequency.hz()` or `Frequency.fromPeriod()`; the type has no public constructor. A frequency is immutable.
- `period` is the time one cycle takes, as a [TimeSpan](time-span.md). `fromPeriod()` takes a `TimeSpan` or a number of milliseconds.
- `toString()` writes the value in Hz, kHz, MHz or GHz with up to three decimals: `"60 Hz"`, `"44.1 kHz"`. The text does not depend on the locale.
- `valueOf()` gives the hertz, so `+frequency` and `a < b` work on frequencies.

## Examples

### Frequency and period

```ts
import { TimeSpan } from "skathi:time";
import { Frequency } from "skathi:units";

Frequency.hz(50).period.totalMilliseconds; // 20
Frequency.fromPeriod(TimeSpan.fromSeconds(2)).hz; // 0.5

String(Frequency.hz(44_100)); // "44.1 kHz"
String(Frequency.fromPeriod(1)); // "1 kHz"
```

### Run a simulation step at a fixed rate

```ts
import { Timer } from "skathi:time";
import { Frequency } from "skathi:units";

const rate = Frequency.hz(20);

export function simulate(step: (seconds: number) => void): Timer {
  const timer = new Timer(rate.period, { repeat: true });
  timer.addEventListener("tick", () => step(rate.period.totalSeconds));
  timer.start();
  return timer;
}
```

## Edge cases

- `Frequency.hz()` throws a `RangeError` when the value is negative or not a finite number.
- `Frequency.fromPeriod()` throws a `RangeError` when the period is 0 or less, or not a finite number or a `TimeSpan`.
- Reading `period` of a frequency of 0 Hz throws a `RangeError`: 0 Hz has no period.

## Related

- [TimeSpan](time-span.md)
- [Timer](timer.md)
- [DataSize](data-size.md)
- [Angle](angle.md)
