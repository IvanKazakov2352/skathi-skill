# BinaryWriter

> A growing buffer that writes arrays of numbers, structs and raw bytes, and hands the result over as a `Uint8Array`.

Source: https://skathi.land/std/binary-writer/

- Kind: Class (skathi:binary)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/binary.rs)

## Syntax

```ts
import { BinaryWriter } from "skathi:binary";

export interface BinaryWriter {
    /** What is written so far, for patching a header. Take it again after writing more. */
    readonly view: DataView;
    readonly length: number;
    /** Each value as `type`; integers wrap as they do in a typed array. */
    writeAll(values: ArrayLike<number>, type: "u8" | "i8" | "u16" | "i16" | "u32" | "i32" | "f32" | "f64"): this;
    /** The layout's fields of `value`, one after another, with no padding between them. */
    writeStruct<L extends StructLayout>(layout: L, value: {
        [K in keyof L]: number | bigint;
    }): this;
    bytes(source: Bytes): this;
    /** The bytes written, handed over without a copy; the writer is empty again. */
    finish(): Uint8Array;
}
new BinaryWriter(options?: { endian?: Endian; initialCapacity?: number; }): BinaryWriter
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options.endian` (optional) | `"little" \| "big"` | The byte order of `writeAll` and `writeStruct`. Default: `"little"`. |
| `options.initialCapacity` (optional) | `number` | Bytes to allocate up front. Default: `256`. |

## Behavior

- The writer grows as it is written to. `initialCapacity` saves the regrowth when the size is known.
- `writeAll`, `writeStruct` and `bytes` return the writer, so calls chain.
- Each method does a batch of work in one call, because a call into the host costs more than a scalar read does.
- `writeAll` has no 64-bit integer type. Write `u64` and `i64` fields with `writeStruct`, or a `BigUint64Array` with `bytes`.
- `writeStruct` takes a [StructLayout](struct-layout.md). A `u64` or `i64` field takes a `bigint` or an integer `number`; a `bigint` wraps to 64 bits.
- An integer type drops a value's fraction and wraps it. `NaN` and the infinities are written as 0.
- `view` covers what was written when you took it. Take it again after writing more.
- After `finish()` the writer is empty and can be used again.
- The module is the same on every platform.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `writeAll(values, type)` | Supported | 0.7.0 | Every value of an array or a typed array as `type`. Integers wrap as they do in a typed array. |
| `writeStruct(layout, value)` | Supported | 0.7.0 | The layout's fields of `value`, one after another with no padding. |
| `bytes(source)` | Supported | 0.7.0 | The bytes of a buffer or a view, copied in. |
| `length` | Supported | 0.7.0 | Bytes written so far. |
| `view` | Supported | 0.7.0 | A `DataView` of what is written, to patch a length or a checksum. |
| `finish()` | Supported | 0.7.0 | The bytes as a `Uint8Array`, handed over without a copy. |

## Examples

### Write a header, the records and a checksum

```ts
import { BinaryReader, BinaryWriter, CRC32 } from "skathi:binary";

const HEADER = { magic: "u32", version: "u16", count: "u16" } as const;

const writer = new BinaryWriter();
writer.writeStruct(HEADER, { magic: 0x534b3031, version: 1, count: 3 });
writer.writeAll([1.5, 2.5, 3.5], "f32");
const bytes = writer.finish();

const reader = new BinaryReader(bytes);
const header = reader.readStruct(HEADER);
const values = reader.readArray(Float32Array, header.count); // Float32Array [1.5, 2.5, 3.5]
const checksum = CRC32.compute(bytes);
```

### Patch the total size into the header

```ts
import { BinaryWriter } from "skathi:binary";

const HEAD = { magic: "u32", size: "u16", id: "i64" } as const;

const writer = new BinaryWriter({ endian: "big", initialCapacity: 4 });
writer.writeStruct(HEAD, { magic: 0xcafebabe, size: 0, id: -2n });
writer
  .writeAll([1.5, -2], "f32")
  .writeAll(new Uint16Array([0x0102]), "u16")
  .bytes(new Uint8Array([0xe5, 0x8e, 0x26, 0x7f]))
  .bytes(new TextEncoder().encode("héllo"));

writer.length; // 34
writer.view.setUint16(4, writer.length);
const bytes = writer.finish();
writer.length; // 0
```

## Edge cases

- `writeAll` with a `type` outside its list, or without one, throws a `TypeError`. `"u64"` and `"i64"` are outside the list.
- `writeStruct` with an unknown field type throws a `TypeError` that names the field. A `value` that is not an object throws a `TypeError`.
- `writeStruct` with a `u64` or `i64` field given a `number` that is not an integer, or one beyond ±2^53, throws a `RangeError`.
- `bytes` with a `source` that is not an `ArrayBuffer`, a typed array or a `DataView` throws a `TypeError`.
- An `endian` other than `"little"` or `"big"` throws a `TypeError`. An `initialCapacity` that is negative or not an integer throws a `RangeError`.

## Types

### Bytes

Bytes read in place: a `NativeBuffer` freed by then throws `InvalidStateError`.

```ts
export type Bytes = BufferSource | NativeBuffer;
```

## Related

- [BinaryReader](binary-reader.md)
- [StructLayout](struct-layout.md)
- [BitWriter](bit-writer.md)
- [VarInt](var-int.md)
- [CRC32](crc32.md)
