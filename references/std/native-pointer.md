# NativePointer

> An address in native memory, as an object and not a number, with reads and writes through it.

Source: https://skathi.land/std/native-pointer/

- Kind: Class (skathi:ffi)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There a blocking call holds only the worker, a `nonblocking` call settles in the worker, and a `NativeCallback` made there runs in the worker. When another thread calls it, a `void` callback still runs in the worker; one that returns a value answers 0 there without running. Once the worker ends, its callbacks return 0 without running anything, and they stop counting toward the 128 open callbacks as soon as its nonblocking calls have returned. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/ffi.rs)

## Syntax

```ts
import { NativePointer } from "skathi:ffi";

static readonly NativePointer.NULL: NativePointer
static NativePointer.of(source: ArrayBuffer | ArrayBufferView | NativeBuffer, offset?: number): NativePointer
static NativePointer.fromAddress(address: bigint | number): NativePointer

readonly pointer.address: bigint
pointer.isNull(): boolean
pointer.offset(bytes: number): NativePointer
pointer.equals(other: NativePointer): boolean
pointer.readCString(maxBytes?: number): string
pointer.readWString(maxUnits?: number): string
pointer.read(length: number): Uint8Array
pointer.write(bytes: ArrayBuffer | ArrayBufferView | NativeBuffer): void
```

## Behavior

- A pointer comes from a call that returns `pointer`, or from a buffer with `NativePointer.of()`. It cannot be constructed.
- `NativePointer.of(buffer)` is for an address the library keeps after the call returns. The pointer keeps the buffer alive, and so does every pointer made from it with `offset()`. For an address used only during a call, declare the parameter as `buffer` and pass the buffer itself.
- A pointer taken from a [`NativeBuffer`](native-buffer.md) holds its memory even after `free()`, so a library that kept the address never writes into memory handed out again. The memory goes back once the buffer is freed and the pointer is collected.
- A returned `NULL` is a pointer object whose `isNull()` is `true`, not `null`. As an argument, `null` and `NativePointer.NULL` are the same.
- `address` is a `bigint`: addresses do not fit a `number` on every system.
- `read(length)` copies bytes out, and `write(bytes)` copies bytes in. Parse what `read()` returns with [`BinaryReader`](binary-reader.md). There is no view over native memory: a copy cannot outlive the memory it came from.
- `readCString()` and `readWString()` stop at the first NUL, or at the limit if one is given.
- Reading and writing are not checked: a wrong address or a length past the end is a fault that ends the app.
- `NativePointer.fromAddress()` needs `"permissions": { "ffiAddress": true }` in sk.config.json. Without it code can only reach memory a listed library handed out or a buffer it owns.

## Examples

### Read a string the library owns, then free it

```ts
import { dlopen } from "skathi:ffi";

const lib = dlopen("report", {
  report_render: { args: ["cstring"], returns: "pointer" },
  report_free: { args: ["pointer"] },
});

const text = lib.symbols.report_render("weekly");
try {
  if (text.isNull()) throw new Error("report_render failed");
  console.log(text.readCString());
} finally {
  lib.symbols.report_free(text);
}
```

### Give a library a buffer it keeps

```ts
import { dlopen, NativePointer } from "skathi:ffi";

const audio = dlopen("mixer", {
  mixer_set_output: { args: ["pointer", "usize"] },
  mixer_render: { args: ["u32"], returns: "u32" },
});

const samples = new Float32Array(4096);
const output = NativePointer.of(samples);
audio.symbols.mixer_set_output(output, samples.length);

audio.symbols.mixer_render(512);
console.log(samples[0]); // written by the library
```

### Read a struct through a pointer

```ts
import { BinaryReader } from "skathi:binary";
import { dlopen } from "skathi:ffi";

const lib = dlopen("sensors", { sensors_latest: { returns: "pointer" } });

// struct reading { uint32_t id; float value; uint64_t at; }
const bytes = lib.symbols.sensors_latest().read(16);
const reading = new BinaryReader(bytes).readStruct({ id: "u32", value: "f32", at: "u64" });
reading.at; // a bigint
```

## Edge cases

- `NativePointer.of()` throws a `TypeError` for an empty or detached buffer, `InvalidStateError` for a freed `NativeBuffer` and a `RangeError` for an offset past its end.
- `NativePointer.fromAddress()` throws `NotAllowedError` without the permission.
- `readCString()`, `readWString()`, `read()` and `write()` throw a `TypeError` on a null pointer.
- `new NativePointer()` throws a `TypeError`.

## Related

- [dlopen()](dlopen.md)
- [FFIType](ffi-types.md)
- [BinaryReader](binary-reader.md)
