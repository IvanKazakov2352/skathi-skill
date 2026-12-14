# BinaryReader

> A cursor that reads typed arrays, structs, byte ranges, text and LEB128 values from a buffer in place.

Source: https://skathi.land/std/binary-reader/

- Kind: Class (skathi:binary)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/binary.rs)

## Syntax

```ts
import { BinaryReader } from "skathi:binary";

export interface BinaryReader {
    /** The byte the next read starts at. Setting it past the end throws a `RangeError`. */
    position: number;
    readonly remaining: number;
    /** The whole source, whatever the position. */
    readonly view: DataView;
    /** `count` elements as a new typed array of `type`, read in the reader's byte order. */
    readArray<T extends NumberArray>(type: new (length: number) => T, count: number): T;
    /** The layout's fields one after another, with no padding between them. */
    readStruct<L extends StructLayout>(layout: L): StructOf<L>;
    /** The next `n` bytes as a view of the source, not a copy. */
    bytes(n: number): Uint8Array;
    /** The next `n` bytes as text; `encoding` is a `TextDecoder` label, `"utf-8"` by default. */
    string(n: number, encoding?: string): string;
    /** `count` unsigned LEB128 values of up to 32 bits. */
    varUints(count: number): Uint32Array;
}
new BinaryReader(source: Bytes, options?: { endian?: Endian; }): BinaryReader

type NumberArray = Int8Array | Uint8Array | Uint8ClampedArray | Int16Array | Uint16Array | Int32Array | Uint32Array | Float16Array | Float32Array | Float64Array | BigInt64Array | BigUint64Array;
```

| Parameter | Type | Description |
| --- | --- | --- |
| `source` | `BufferSource \| NativeBuffer` | An `ArrayBuffer`, a typed array, a `DataView` or a [`NativeBuffer`](native-buffer.md). It is read in place, without a copy. |
| `options.endian` (optional) | `"little" \| "big"` | The byte order of `readArray` and `readStruct`. Default: `"little"`. |

## Behavior

- Each method does a batch of work in one call, because a call into the host costs more than a scalar read does. For one scalar at a time, read it from `reader.view`, a standard `DataView`, at `reader.position`, and move `position` yourself.
- The reader does not copy the source. A reader over a typed array or a `DataView` covers that view's bytes only, and `position` counts from the view's start.
- A reader over a `NativeBuffer` throws `InvalidStateError` from every read once the buffer is freed, or once it has been handed to a nonblocking FFI call; make a new reader after such a call.
- `readArray` returns a new typed array that owns its data. It takes any typed array constructor, the `BigInt64Array`, `BigUint64Array` and `Float16Array` ones included.
- `bytes(n)` returns a view that shares the source's buffer: a write through it changes the source.
- `string` does not remove a byte order mark, and bytes that are not valid in the encoding decode to U+FFFD.
- `readStruct` takes a [StructLayout](struct-layout.md). Declare the layout `as const` and the result is typed by it.
- Every read moves `position` past what it read.
- The module is the same on every platform.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `position` | Supported | 0.7.0 | The byte the next read starts at. Assignable. |
| `remaining` | Supported | 0.7.0 | Bytes from `position` to the end. |
| `view` | Supported | 0.7.0 | A `DataView` of the whole source, whatever the position. |
| `readArray(Type, count)` | Supported | 0.7.0 | `count` elements as a new `Type` (`Float32Array`, `Uint16Array`, …), read in the reader's byte order. |
| `readStruct(layout)` | Supported | 0.7.0 | An object with the layout's fields, read one after another with no padding. |
| `bytes(n)` | Supported | 0.7.0 | The next `n` bytes as a `Uint8Array` over the source, not a copy. |
| `string(n, encoding?)` | Supported | 0.7.0 | The next `n` bytes as text. `encoding` is any `TextDecoder` label, `"utf-8"` by default. |
| `varUints(count)` | Supported | 0.7.0 | `count` unsigned LEB128 values of up to 32 bits, as a `Uint32Array`. |

## Examples

### Read a header and the records after it

```ts
import { BinaryReader } from "skathi:binary";

const HEADER = { magic: "u32", version: "u16", count: "u16" } as const;

export function readSamples(file: ArrayBuffer): Float32Array {
  const reader = new BinaryReader(file);
  const header = reader.readStruct(HEADER);
  if (header.magic !== 0x534b3031) throw new Error("Not a sample file.");
  return reader.readArray(Float32Array, header.count);
}
```

### A big-endian record with LEB128 values and text

```ts
import { BinaryReader } from "skathi:binary";

const bytes = new Uint8Array([0x01, 0x02, 0xe5, 0x8e, 0x26, 0x7f, 0x68, 0xc3, 0xa9, 0x6c, 0x6c, 0x6f]);
const reader = new BinaryReader(bytes, { endian: "big" });

reader.readArray(Uint16Array, 1); // Uint16Array [0x0102]
reader.varUints(2); // Uint32Array [624485, 127]
reader.string(6); // "héllo"
reader.remaining; // 0
```

### One scalar at a time through the DataView

```ts
import { BinaryReader } from "skathi:binary";

export function readTag(reader: BinaryReader): number {
  const tag = reader.view.getUint8(reader.position);
  reader.position += 1;
  return tag;
}
```

### A byte range that shares the source

```ts
import { BinaryReader } from "skathi:binary";

const source = new Uint8Array([9, 8, 7, 6, 5]);
const reader = new BinaryReader(source.subarray(1));
reader.position = 1;

const window = reader.bytes(2); // Uint8Array [7, 6]
window.buffer === source.buffer; // true
window.byteOffset; // 2
```

## Edge cases

- A read past the end throws a `RangeError` and leaves `position` where it was: `BinaryReader.bytes: 1 bytes wanted, 0 remain`.
- Setting `position` past the end throws a `RangeError`. The end itself is allowed.
- A count, a length or a position that is negative or not an integer throws a `RangeError`.
- A `source` that is not an `ArrayBuffer`, a typed array or a `DataView` throws a `TypeError`. So does an `endian` other than `"little"` or `"big"`.
- `readArray` with a `type` that is not a typed array constructor throws a `TypeError`.
- `readStruct` with an unknown field type throws a `TypeError` that names the field: `BinaryReader.readStruct: field "a" has the type "u24"; use u8, i8, u16, i16, u32, i32, u64, i64, f32 or f64`.
- `string` with a label the host does not know throws a `RangeError`.
- `varUints` throws a `RangeError` for a value cut short by the end, a value that does not fit 32 bits, or a `count` larger than the bytes that remain. `position` stays where it was.

## Types

### Bytes

Bytes read in place: a `NativeBuffer` freed by then throws `InvalidStateError`.

```ts
export type Bytes = BufferSource | NativeBuffer;
```

## Related

- [BinaryWriter](binary-writer.md)
- [StructLayout](struct-layout.md)
- [BitReader](bit-reader.md)
- [VarInt](var-int.md)
- [Endian](endian.md)
- [Encoding](encoding.md)
