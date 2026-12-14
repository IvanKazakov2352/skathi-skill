# struct()

> Describes a C struct, to pass or return it by value and to pack and unpack its bytes.

Source: https://skathi.land/std/ffi-struct/

- Kind: Function (skathi:ffi)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There a blocking call holds only the worker, a `nonblocking` call settles in the worker, and a `NativeCallback` made there runs in the worker. When another thread calls it, a `void` callback still runs in the worker; one that returns a value answers 0 there without running. Once the worker ends, its callbacks return 0 without running anything, and they stop counting toward the 128 open callbacks as soon as its nonblocking calls have returned. [Workers](../guides/workers.md)

## Syntax

```ts
import { struct } from "skathi:ffi";

struct(fields: { [name: string]: FieldType }): StructType

type FieldType =
  | "bool"
  | "i8" | "u8" | "i16" | "u16" | "i32" | "u32"
  | "i64" | "u64" | "isize" | "usize"
  | "f32" | "f64"
  | "pointer"
  | StructType           // a nested struct
  | [FieldType, number]  // a fixed array

readonly type.size: number
readonly type.align: number
readonly type.offsets: { [name: string]: number }
readonly type.fields: { [name: string]: FieldType }
type.pack(value: object): Uint8Array
type.unpack(bytes: ArrayBuffer | ArrayBufferView, byteOffset?: number): object
```

## Behavior

- The fields are laid out in the order they are written, as a C compiler lays them out: each at a multiple of its own size, and the struct padded to a multiple of its widest field. `size`, `align` and `offsets` say where everything landed. A packed struct (`#pragma pack`) is not this layout.
- A struct type in `args` or as `returns` of a [`dlopen()`](dlopen.md) signature is a struct **by value**. The host follows the calling convention of the platform: registers, the stack or a hidden pointer, whichever the C compiler would use for that struct.
- An argument is an object of the fields. A field left out is zero, and so is the padding. Bytes that already hold the struct, an `ArrayBuffer` or a typed array of exactly `size` bytes, are taken as they are.
- A returned struct is a new object. Fields convert as the [types](ffi-types.md) do: the 64-bit integers are bigints, a `pointer` is a [`NativePointer`](native-pointer.md), a nested struct is an object and an array is an array.
- For a function that takes a **pointer** to a struct, declare the parameter as `buffer` and pass `type.pack(value)`; after the call `type.unpack(bytes)` reads what the function wrote.
- `unpack()` of bytes that hold a pointer that is not null needs `"permissions": { "ffiAddress": true }`, as `NativePointer.fromAddress()` does: the bytes could have come from anywhere. A struct a function returns by value has no such limit.
- A string is not a field type: in C the field is a `pointer`, or a fixed array of `u8` or `u16` for text stored in the struct.
- A struct by value does not go with `variadic`, and a [`NativeCallback`](native-callback.md) takes and returns none. A struct is at most 65536 bytes.

## Examples

### A struct returned by value

sk.config.json: "permissions": { "ffi": [{ "name": "crt", "path": { "windows": "$SYSTEM/msvcrt", "macos": "$SYSTEM/libSystem.B.dylib", "linux": "$SYSTEM/libc.so.6" } }] }

```ts
import { dlopen, struct } from "skathi:ffi";

// typedef struct { int quot; int rem; } div_t;
const DivT = struct({ quot: "i32", rem: "i32" });

const crt = dlopen("crt", {
  div: { args: ["i32", "i32"], returns: DivT },
});

crt.symbols.div(17, 5); // { quot: 3, rem: 2 }
```

### By value and by pointer in one call

sk.config.json: "permissions": { "ffi": [{ "name": "user32", "path": "$SYSTEM/user32" }] }

```ts
import { dlopen, struct } from "skathi:ffi";

const Point = struct({ x: "i32", y: "i32" });
const Rect = struct({ left: "i32", top: "i32", right: "i32", bottom: "i32" });

const user32 = dlopen("user32", {
  // BOOL GetCursorPos(POINT *out);
  GetCursorPos: { args: ["buffer"], returns: "i32" },
  // BOOL PtInRect(const RECT *rect, POINT point);
  PtInRect: { args: ["buffer", Point], returns: "i32" },
});

const at = new Uint8Array(Point.size);
user32.symbols.GetCursorPos(at);
const cursor = Point.unpack(at); // { x, y }

const area = Rect.pack({ left: 0, top: 0, right: 800, bottom: 600 });
export const inside = user32.symbols.PtInRect(area, cursor) !== 0;
```

### Nested structs and arrays

```ts
import { struct } from "skathi:ffi";

const Color = struct({ r: "u8", g: "u8", b: "u8", a: "u8" });
const Vertex = struct({
  position: ["f32", 3],
  color: Color,
  id: "u64",
});

Vertex.size;    // 24
Vertex.offsets; // { position: 0, color: 12, id: 16 }

const bytes = Vertex.pack({ position: [0, 1, 0], color: { r: 255, a: 255 }, id: 7n });
Vertex.unpack(bytes).color; // { r: 255, g: 0, b: 0, a: 255 }
```

## Edge cases

- `TypeError`: no fields, a field type that is not in the list, a value that does not fit its field's type, an array of another length, bytes of another size than the struct.
- `RangeError`: an integer that does not fit its field, a struct over 65536 bytes, `unpack()` past the end of the bytes.
- `NotAllowedError`: `unpack()` met a pointer that is not null, and the config has no `"ffiAddress"`.

## Types

### Packed

What a struct is written from. A field left out is zero.

```ts
export type Packed<F extends StructFields> = {
    readonly [K in keyof F]?: Given<F[K]>;
};
```

### StructFields

```ts
export type StructFields = Readonly<Record<string, FieldType>>;
```

### Unpacked

What a struct reads as.

```ts
export type Unpacked<F extends StructFields> = {
    -readonly [K in keyof F]: Read<F[K]>;
};
```

## Related

- [dlopen()](dlopen.md)
- [FFIType](ffi-types.md)
- [NativePointer](native-pointer.md)
- [StructLayout](struct-layout.md)
