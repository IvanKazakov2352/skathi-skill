# DataSize

> A number of bytes that parses, converts between decimal and binary units, and formats for a locale.

Source: https://skathi.land/std/data-size/

- Kind: Class (skathi:units)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/units.rs)

## Syntax

```ts
import { DataSize, type DataUnit } from "skathi:units";

export interface DataSize {
    readonly bytes: number;
    /** The size in `unit`: `kB` is 1000 bytes, `KiB` is 1024. */
    to(unit: DataUnit): number;
    /**
     * The size in the largest unit that leaves at least 1, with one decimal: `"1.5 GB"`. `binary`
     * counts in 1024s and writes `GiB`. `locale` is the app's by default.
     */
    format(options?: {
        binary?: boolean;
        locale?: string | string[];
    }): string;
    toString(): string;
    valueOf(): number;
}
DataSize.bytes(count: number): DataSize
/** `"512"`, `"10 MB"`, `"1.5GiB"`; the unit in either case. Throws a `SyntaxError`. */
DataSize.parse(text: string): DataSize

export type DataUnit = "B" | "kB" | "MB" | "GB" | "TB" | "PB" | "KiB" | "MiB" | "GiB" | "TiB" | "PiB";
```

## Behavior

- A size is made by `DataSize.bytes()` or `DataSize.parse()`; the type has no public constructor. A size is immutable.
- The units are `B`, the decimal `kB`, `MB`, `GB`, `TB`, `PB` (1000 bytes to the step) and the binary `KiB`, `MiB`, `GiB`, `TiB`, `PiB` (1024).
- `parse()` reads a number and a unit, with or without a space between them: `"10 MB"`, `"1.5GiB"`. The unit may be in either case. A bare number is a number of bytes: `"512"`.
- `to(unit)` gives the size in that unit as a number. Here the unit is written exactly as in the list.
- `format()` picks the largest unit that leaves at least 1 and keeps one decimal: `"1.5 GB"`. `binary: true` counts in 1024s and writes `GiB`. A size under one kB or KiB is written in bytes.
- The number is written for `locale`, the app's by default, by `Intl.NumberFormat`: `"1,5 MB"` in German. For the decimal units `Intl.NumberFormat` writes the unit as well, in its short form. The binary unit names are always written as in the list.
- With [`"intl": "invariant"`](../sk-config.md#intl) in sk.config.json, the text is the root locale's form, whatever locale is asked for.
- `toString()` is `format()` without options, so `String(size)` gives `"1.5 GB"` in the app's locale.
- `valueOf()` gives the bytes, so `+size` and `a < b` work on sizes.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `B` | Supported | 0.7.0 | One byte. |
| `kB` | Supported | 0.7.0 | Decimal: 1000 bytes. |
| `MB` | Supported | 0.7.0 | Decimal: 1000 kB. |
| `GB` | Supported | 0.7.0 | Decimal: 1000 MB. |
| `TB` | Supported | 0.7.0 | Decimal: 1000 GB. |
| `PB` | Supported | 0.7.0 | Decimal: 1000 TB. |
| `KiB` | Supported | 0.7.0 | Binary: 1024 bytes. |
| `MiB` | Supported | 0.7.0 | Binary: 1024 KiB. |
| `GiB` | Supported | 0.7.0 | Binary: 1024 MiB. |
| `TiB` | Supported | 0.7.0 | Binary: 1024 GiB. |
| `PiB` | Supported | 0.7.0 | Binary: 1024 TiB. |

## Examples

### Parse, convert and format

```ts
import { DataSize } from "skathi:units";

const size = DataSize.parse("1.5 GiB");

size.bytes; // 1610612736
size.to("MiB"); // 1536
DataSize.bytes(2_500).to("kB"); // 2.5

DataSize.bytes(1_500_000_000).format({ locale: "en" }); // "1.5 GB"
size.format({ binary: true, locale: "en" }); // "1.5 GiB"
DataSize.bytes(1_500_000).format({ locale: "de" }); // "1,5 MB"

DataSize.parse("1 MB") > DataSize.parse("999 kB"); // true
```

### Refuse a file over a configured limit

```ts
import { DataSize } from "skathi:units";

const limit = DataSize.parse("25 MB");

export function check(file: File): string | null {
  const size = DataSize.bytes(file.size);
  if (size <= limit) return null;
  return file.name + " is " + size.format() + ". The limit is " + limit.format() + ".";
}
```

## Edge cases

- `DataSize.parse()` throws a `SyntaxError` for text that does not start with a number or that names an unknown unit (`"3 parsecs"`). A leading sign is not read.
- `DataSize.parse()` throws a `TypeError` when the argument is not a string.
- `DataSize.bytes()` throws a `RangeError` when the count is not a finite number.
- `to()` throws a `TypeError` for a unit that is not in the list. It does not accept another case: `"mb"` throws.

## Related

- [Frequency](frequency.md)
- [Angle](angle.md)
- [TimeSpan](time-span.md)
