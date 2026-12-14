# BitWriter

> Packs values of 1 to 32 bits into bytes, high bit first or low bit first.

Source: https://skathi.land/std/bit-writer/

- Kind: Class (skathi:binary)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/binary.rs)

## Syntax

```ts
import { BitWriter } from "skathi:binary";

export interface BitWriter {
    /** The low `bits` bits (1 to 32) of `value`. */
    write(value: number, bits: number): this;
    writeMany(values: ArrayLike<number>, bits: number): this;
    /** The bytes written, the last one padded with zero bits; the writer is empty again. */
    finish(): Uint8Array;
}
new BitWriter(order?: BitOrder): BitWriter
```

| Parameter | Type | Description |
| --- | --- | --- |
| `order` (optional) | `"msb" \| "lsb"` | Which bit of a byte is filled first. Default: `"msb"`. |

## Behavior

- A value is 1 to 32 bits. `write(value, bits)` writes the low `bits` bits of `value`; higher bits are dropped.
- `writeMany(values, bits)` writes every value of an array or a typed array with the same width, in one call.
- The order is `"msb"` by default: a byte's high bit comes first, as in most network formats and in JPEG. `"lsb"` takes the low bit first, as DEFLATE does. Pass the same order to the reader and the writer.
- `write` and `writeMany` return the writer, so calls chain.
- `finish()` returns the bytes as a new `Uint8Array` and pads the last byte with zero bits. The writer is empty again and can be reused.
- The module is the same on every platform.

## Examples

### Pack a 3-bit tag and three 2-bit values

```ts
import { BitWriter } from "skathi:binary";

new BitWriter().write(5, 3).writeMany([1, 2, 3], 2).finish();
// Uint8Array [173, 128]: 101 01 10 11, then 1 and seven zero bits

new BitWriter("lsb").write(5, 3).writeMany([1, 2, 3], 2).finish();
// Uint8Array [205, 1]
```

## Edge cases

- A `bits` outside 1 to 32, or not an integer, throws a `RangeError`.
- An `order` other than `"msb"` or `"lsb"` throws a `TypeError`.

## Types

### BitOrder

```ts
export type BitOrder = "msb" | "lsb";
```

## Related

- [BitReader](bit-reader.md)
- [BinaryWriter](binary-writer.md)
