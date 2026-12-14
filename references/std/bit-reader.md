# BitReader

> Reads values of 1 to 32 bits from a `Uint8Array`, high bit first or low bit first.

Source: https://skathi.land/std/bit-reader/

- Kind: Class (skathi:binary)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/binary.rs)

## Syntax

```ts
import { BitReader } from "skathi:binary";

export interface BitReader {
    /** The next `bits` bits (1 to 32) as an unsigned number. */
    read(bits: number): number;
    readMany(bits: number, count: number): Uint32Array;
    /** Skips to the next byte boundary. */
    align(): void;
}
new BitReader(source: Uint8Array, order?: BitOrder): BitReader
```

| Parameter | Type | Description |
| --- | --- | --- |
| `source` | `Uint8Array` | The bytes to read. They are read in place. |
| `order` (optional) | `"msb" \| "lsb"` | Which bit of a byte comes first. Default: `"msb"`. |

## Behavior

- A value is 1 to 32 bits. `read(bits)` returns the next `bits` bits as an unsigned number.
- `readMany(bits, count)` returns `count` values of `bits` bits each as a `Uint32Array`, in one call.
- The order is `"msb"` by default: a byte's high bit comes first, as in most network formats and in JPEG. `"lsb"` takes the low bit first, as DEFLATE does. Pass the same order to the reader and the writer.
- `align()` skips to the next byte boundary. At a boundary it does nothing.
- The module is the same on every platform.

## Examples

### Read packed fields

```ts
import { BitReader, BitWriter } from "skathi:binary";

const packed = new BitWriter().write(5, 3).writeMany([1, 2, 3], 2).finish(); // Uint8Array [173, 128]

const bits = new BitReader(packed);
bits.read(3); // 5
bits.readMany(2, 3); // Uint32Array [1, 2, 3]
bits.align();
```

### DEFLATE's bit order

```ts
import { BitReader } from "skathi:binary";

const bits = new BitReader(new Uint8Array([205, 1]), "lsb");
bits.read(3); // 5
bits.readMany(2, 3); // Uint32Array [1, 2, 3]
```

## Edge cases

- A read past the end throws a `RangeError`: `BitReader.read: 1 bits wanted, 0 remain`.
- A `bits` outside 1 to 32, or not an integer, throws a `RangeError`.
- A `source` that is not a typed array throws a `TypeError`. So does an `order` other than `"msb"` or `"lsb"`.

## Types

### BitOrder

```ts
export type BitOrder = "msb" | "lsb";
```

## Related

- [BitWriter](bit-writer.md)
- [BinaryReader](binary-reader.md)
