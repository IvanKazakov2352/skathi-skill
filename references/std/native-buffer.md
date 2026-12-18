# NativeBuffer

> Memory the host allocates, seen from JS as an `ArrayBuffer` without a copy, and freed when you say so.

Source: https://skathi.land/std/native-buffer/

- Kind: Class (skathi:memory)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/memory.rs)

## Syntax

```ts
import { NativeBuffer } from "skathi:memory";

export interface NativeBuffer {
    /** 0 once freed. */
    readonly byteLength: number;
    /** An `ArrayBuffer` over the memory. Detached, and so empty, once the buffer is freed. */
    readonly buffer: ArrayBuffer;
    readonly freed: boolean;
    /** Detaches `buffer` and every view of it, and gives the memory back. A second call does nothing. */
    free(): void;
}
/** Zeroed unless `zeroed: false`; `alignment` is a power of two up to 65536, 16 by default. */
NativeBuffer.alloc(byteLength: number, options?: { zeroed?: boolean; alignment?: number; }): NativeBuffer
```

| Parameter | Type | Description |
| --- | --- | --- |
| `byteLength` | `number` | The size in bytes. 0 is allowed. |
| `options.zeroed` (optional) | `boolean` | `false` skips clearing the memory, which then holds whatever was there before. Default: `true`. |
| `options.alignment` (optional) | `number` | The address is a multiple of it: a power of two up to 65536. Default: `16`. |

## Behavior

- The memory lives until `free()` or until the buffer is collected, whichever comes first. The collector is told the size, but it runs when it decides to: free a large buffer as soon as you are done with it.
- After `free()` no JS view can reach the memory: views of a detached buffer have length 0, a read or a write through a `DataView` throws a `TypeError`, and a write through a typed array goes nowhere.
- Passing a freed buffer to `BinaryReader`, an FFI call, `NativePointer.of()`, an `ImageDecoder` or a `MemoryView` throws `InvalidStateError`. A `BinaryReader` made before throws it from its next read.
- An FFI call takes a `NativeBuffer` for a `buffer` parameter. A callback that frees it during the call does not free it under the library: the memory goes back once the call returns.
- A nonblocking FFI call works on the memory in place, without the copy a typed array gets. Until it settles, `buffer` is detached, as after a transfer, and the buffer cannot be passed anywhere else; afterwards `buffer` is a new `ArrayBuffer` over the same memory. Make views again after the call.
- `buffer.transfer()` moves the memory to the new `ArrayBuffer`, and the `NativeBuffer` counts as freed.
- Pass the buffer directly to [`Simd`](simd.md) to process all its elements without a copy. To work on part of it, pass a typed array over that range.
- A native module returns and takes them as `skathi::NativeBuffer`, without a copy: a buffer made in Rust is this class, and a task has the buffer the way a nonblocking FFI call does. See [native module values](../embedding/native-modules/values.md#nativebuffer).
- `new NativeBuffer()` throws a `TypeError`: buffers come from `NativeBuffer.alloc()` or an [`Arena`](arena.md).
- The module is the same on every platform.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `byteLength` | Supported | 0.7.0 | The size in bytes; 0 once freed. |
| `buffer` | Supported | 0.7.0 | An `ArrayBuffer` over the memory. Make typed arrays and `DataView`s of it as of any other. |
| `freed` | Supported | 0.7.0 | `true` after `free()`, or once `buffer` was transferred away. |
| `free()` | Supported | 0.7.0 | Detaches `buffer`: every typed array and `DataView` over it reads as empty from then on. A second call does nothing. |

## Examples

### Fill a buffer, hand it to C, give the memory back

```ts
import { dlopen } from "skathi:ffi";
import { NativeBuffer } from "skathi:memory";

const codec = dlopen("codec", { encode: { args: ["buffer", "usize"], returns: "i32" } });

const frame = NativeBuffer.alloc(1920 * 1080 * 4);
try {
  new Uint8Array(frame.buffer).fill(255);
  codec.symbols.encode(frame, frame.byteLength);
} finally {
  frame.free();
}
```

### Views die with the buffer

```ts
import { NativeBuffer } from "skathi:memory";

const scratch = NativeBuffer.alloc(16);
const bytes = new Uint8Array(scratch.buffer);
bytes[0] = 7;
scratch.free();

bytes.length; // 0
scratch.freed; // true
```

## Edge cases

- `alloc()` throws a `RangeError` for a negative or fractional size, an alignment that is not a power of two up to 65536, or memory that cannot be had.

## Related

- [Arena](arena.md)
- [MemoryView](memory-view.md)
- [NativePointer](native-pointer.md)
- [BinaryReader](binary-reader.md)
- [Simd](simd.md)
