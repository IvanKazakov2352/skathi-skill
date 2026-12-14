# FFIType

> The C types a signature can name, and the JS value each one takes and gives back.

Source: https://skathi.land/std/ffi-types/

- Kind: Type (skathi:ffi)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There a blocking call holds only the worker, a `nonblocking` call settles in the worker, and a `NativeCallback` made there runs in the worker. When another thread calls it, a `void` callback still runs in the worker; one that returns a value answers 0 there without running. Once the worker ends, its callbacks return 0 without running anything, and they stop counting toward the 128 open callbacks as soon as its nonblocking calls have returned. [Workers](../guides/workers.md)

## Syntax

```ts
type FFIType =
  | "void" | "bool"
  | "i8" | "u8" | "i16" | "u16" | "i32" | "u32"
  | "i64" | "u64" | "isize" | "usize"
  | "f32" | "f64"
  | "pointer" | "buffer" | "cstring" | "wstring"
```

## Behavior

- One table converts values for every call, so a `7` behaves the same whether the engine holds it as an integer or as a double.
- An integer is cut to its declared width on the way in and extended from it on the way out. A C function that returns `uint8_t` and leaves noise in the rest of the register still gives 0 to 255.
- `u32` stays unsigned: 2^31 comes back as 2147483648, not as a negative number.
- A `cstring` argument with a NUL character in it is a `TypeError`: the C side would see the text cut short.
- A string argument is encoded on every call. For a string passed many times, encode it once, keep it in a typed array and declare the parameter as `buffer`.
- A returned `cstring` or `wstring` is read up to its NUL. If the library allocated it and expects you to free it, declare the return as `pointer`, read it with `readCString()` and pass the pointer to the library's free function.
- A struct by value is not one of these names: it is a type made with [`struct()`](ffi-struct.md), put in the signature where a name would be.
- A function pointer is a `pointer`: pass the `pointer` of a [`NativeCallback`](native-callback.md).

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `"void"` | Supported | 0.7.0 | A return type only. The call returns `undefined`. |
| `"bool"` | Supported | 0.7.0 | `true` or `false`, nothing else. C `bool` or `_Bool`. |
| `"i8" "u8" "i16" "u16" "i32" "u32"` | Supported | 0.7.0 | Takes an integer `number` or a `bigint` that fits; returns a `number`. `int` is `i32`, and `long` is `i32` on Windows and `i64` elsewhere. |
| `"i64" "u64" "isize" "usize"` | Supported | 0.7.0 | Takes a `bigint`, or a `number` up to 2^53 − 1; always returns a `bigint`. `size_t` is `usize`. |
| `"f32" "f64"` | Supported | 0.7.0 | A `number`. `f32` is rounded to single precision on the way in. |
| `"pointer"` | Supported | 0.7.0 | Takes a [`NativePointer`](native-pointer.md) or `null`; returns a `NativePointer`, which is null for `NULL`. A number, a string or a buffer is a `TypeError`. |
| `"buffer"` | Supported | 0.7.0 | An argument only. Takes an `ArrayBuffer`, a typed array, a `DataView` or a [`NativeBuffer`](native-buffer.md) and passes the address of its bytes, without a copy; `null` passes `NULL`. The address is good for this call only. A `NativeBuffer` freed during the call, by a callback, stays allocated until the call returns; one already freed throws `InvalidStateError`. |
| `"cstring"` | Supported | 0.7.0 | Takes a JS string and passes it as NUL-terminated UTF-8, encoded for this call; `null` passes `NULL`. As a return type it copies the text into a JS string (`null` for `NULL`) and does not free the C buffer. |
| `"wstring"` | Supported | 0.7.0 | The same as NUL-terminated UTF-16: the `W` functions of Windows. It is 16-bit on every platform, so it is not `wchar_t*` on macOS and Linux. |

## Examples

### 64-bit values are bigints, on every path

```ts
import { dlopen } from "skathi:ffi";

const crt = dlopen("crt", {
  strlen: { args: ["cstring"], returns: "usize" },
  abs: { args: ["i32"], returns: "i32" },
});

crt.symbols.strlen("héllo"); // 6n: bytes of UTF-8
crt.symbols.abs(-5);         // 5
crt.symbols.abs(-5n);        // 5
crt.symbols.abs(1.5);        // TypeError: argument 1 (i32) must be an integer
crt.symbols.abs(2 ** 31);    // RangeError: 2147483648 does not fit i32
```

### A buffer as an out-parameter

```ts
import { dlopen } from "skathi:ffi";

const kernel32 = dlopen("kernel32", {
  GetEnvironmentVariableW: { args: ["wstring", "buffer", "u32"], returns: "u32" },
});

const out = new Uint16Array(260);
const length = kernel32.symbols.GetEnvironmentVariableW("SystemRoot", out, out.length);
String.fromCharCode(...out.subarray(0, length)); // "C:\\Windows"
```

## Related

- [dlopen()](dlopen.md)
- [struct()](ffi-struct.md)
- [NativePointer](native-pointer.md)
- [StructLayout](struct-layout.md)
