# StructLayout

> An object of field names and types that tells `readStruct` and `writeStruct` which scalars follow each other.

Source: https://skathi.land/std/struct-layout/

- Kind: Type (skathi:binary)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { type StructLayout, type FieldType, type StructOf } from "skathi:binary";

export type StructLayout = Record<string, FieldType>;

export type FieldType = "u8" | "i8" | "u16" | "i16" | "u32" | "i32" | "u64" | "i64" | "f32" | "f64";

export type StructOf<L extends StructLayout> = {
    [K in keyof L]: L[K] extends "u64" | "i64" ? bigint : number;
};
```

## Behavior

- Fields follow each other with no padding, in the order the object lists them.
- `u64` and `i64` are `bigint`, the rest are `number`.
- Declare a layout `as const` and the result of `readStruct` is typed by it.
- Every field uses the byte order of the reader or the writer.
- A layout is a plain object. Keep it in a constant and pass the same one to the reader and the writer.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `u8` | Supported | 0.7.0 | 1 byte, unsigned. A `number`. |
| `i8` | Supported | 0.7.0 | 1 byte, signed. A `number`. |
| `u16` | Supported | 0.7.0 | 2 bytes, unsigned. A `number`. |
| `i16` | Supported | 0.7.0 | 2 bytes, signed. A `number`. |
| `u32` | Supported | 0.7.0 | 4 bytes, unsigned. A `number`. |
| `i32` | Supported | 0.7.0 | 4 bytes, signed. A `number`. |
| `u64` | Supported | 0.7.0 | 8 bytes, unsigned. A `bigint`. |
| `i64` | Supported | 0.7.0 | 8 bytes, signed. A `bigint`. |
| `f32` | Supported | 0.7.0 | 4 bytes, IEEE 754 single precision. A `number`. |
| `f64` | Supported | 0.7.0 | 8 bytes, IEEE 754 double precision. A `number`. |

## Examples

### One layout for both directions

```ts
import { BinaryReader, BinaryWriter } from "skathi:binary";

const HEAD = { magic: "u32", size: "u16", id: "i64" } as const;

const bytes = new BinaryWriter({ endian: "big" }).writeStruct(HEAD, { magic: 0xcafebabe, size: 34, id: -2n }).finish();
bytes.length; // 14

const head = new BinaryReader(bytes, { endian: "big" }).readStruct(HEAD);
head.magic; // 3405691582 (0xcafebabe)
head.size; // 34
head.id; // -2n
```

## Edge cases

- A field type outside the list throws a `TypeError` that names the field: `BinaryReader.readStruct: field "a" has the type "u24"; use u8, i8, u16, i16, u32, i32, u64, i64, f32 or f64`.
- A layout that is not an object throws a `TypeError`.

## Related

- [BinaryReader](binary-reader.md)
- [BinaryWriter](binary-writer.md)
- [i64, u64](integer-types-64.md)
