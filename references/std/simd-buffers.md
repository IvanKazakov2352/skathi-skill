# F32Buffer, F64Buffer, I32Buffer, I64Buffer, U8Buffer

> The typed arrays and native memory accepted by SIMD operations and kernels.

Source: https://skathi.land/std/simd-buffers/

- Kind: Type (skathi:intrinsics)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { type F32Buffer, type F64Buffer, type I32Buffer, type I64Buffer, type U8Buffer } from "skathi:intrinsics";

export type F32Buffer = NativeBuffer | Float32Array<ArrayBuffer>;

export type F64Buffer = NativeBuffer | Float64Array<ArrayBuffer>;

export type I32Buffer = NativeBuffer | Int32Array<ArrayBuffer>;

export type I64Buffer = NativeBuffer | BigInt64Array<ArrayBuffer>;

export type U8Buffer = NativeBuffer | Uint8Array<ArrayBuffer>;
```

## Behavior

- The suffix tells how the operation reads a [`NativeBuffer`](native-buffer.md). For example, `addF32` reads four bytes per float and `addF64` reads eight. You can mix native buffers and typed arrays in the same call.
- For a comparison mask, use an `Int32Array` for 32-bit values or a `BigInt64Array` for double precision. The latter holds `-1n` for true and `0n` for false. You can also use native memory with the same number of bytes as the values. The `I64Buffer` type is for masks.
- If you allocate a buffer with `zeroed: false`, initialize every byte you use as input. An output buffer can start uninitialized when it is separate from all inputs.
- All ranges must have the same byte length. Use `subarray()` or a typed array over `native.buffer` to choose a range. Both use the same memory without copying it. No special SIMD alignment is needed.
- In an [F32](simd-kernel-f32.md), [F64](simd-kernel-f64.md) or [I32](simd-kernel-i32.md) kernel, the second and third inputs to `run()` can also be numbers. The destination and first input must always be buffers.
- The destination may cover exactly the same bytes as an input or be disjoint from it. Inputs may overlap one another. The host checks the ranges before writing.
- An empty live range is valid. The host handles any elements left over after the last full vector. `shuffleBytes` requires complete 16-byte blocks.

## Examples

### Apply a gain to a range of native samples

```ts
import { Simd } from "skathi:intrinsics";
import { NativeBuffer } from "skathi:memory";

const audio = NativeBuffer.alloc(4 * Float32Array.BYTES_PER_ELEMENT);
try {
  const samples = new Float32Array(audio.buffer);
  samples.set([1, 0.5, 0.25, 1]);
  const middle = samples.subarray(1, 3);
  const double = Simd.kernelF32((x) => x.mul(2));
  double.run(middle, middle);
  Simd.sumF32(audio); // 3.5
} finally {
  audio.free();
}
```

## Edge cases

- `TypeError` for the wrong typed array kind or a view over shared or resizable memory. Pass a fixed, unshared typed array or a native buffer.
- `RangeError` for mismatched byte lengths, a typed array view of 4 GiB or more, a partial element or shuffle block, a destination that partly overlaps an input, or a shift count that is not an integer from 0 to 31.
- `InvalidStateError` for a detached view, a freed native buffer or a buffer lent to an asynchronous native call. Wait for the call to finish and create fresh views.

## Related

- [Simd](simd.md)
- [Simd.kernelF32()](simd-kernel-f32.md)
- [Simd.kernelF64()](simd-kernel-f64.md)
- [Simd.kernelI32()](simd-kernel-i32.md)
- [NativeBuffer](native-buffer.md)
- [Arena](arena.md)
