# Simd

> Processes a whole range of numbers in a single native call. The host chooses SIMD instructions for the current processor and can fall back to scalar arithmetic.

Source: https://skathi.land/std/simd/

- Kind: Namespace (skathi:intrinsics)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Simd } from "skathi:intrinsics";

/** End the expression with sum, min, max or dot to return one number from run().
Describes a pure f32 expression with up to 64 operations and 16 distinct constants. */
Simd.kernelF32(build: (a: F32Expr, b: F32Expr, c: F32Expr) => F32ReductionExpr): ReductionF32
Simd.kernelF32(build: (a: F32Expr, b: F32Expr, c: F32Expr) => F32Expr): KernelF32
/** End the expression with sum, min, max or dot to return one number from run().
Describes a pure f64 expression with up to 64 operations and 16 distinct constants. */
Simd.kernelF64(build: (a: F64Expr, b: F64Expr, c: F64Expr) => F64ReductionExpr): ReductionF64
Simd.kernelF64(build: (a: F64Expr, b: F64Expr, c: F64Expr) => F64Expr): KernelF64
/** End the expression with sum, min, max or dot to return one signed integer from run().
Describes a pure signed i32 expression with up to 64 operations and 16 distinct constants. */
Simd.kernelI32(build: (a: I32Expr, b: I32Expr, c: I32Expr) => I32ReductionExpr): ReductionI32
Simd.kernelI32(build: (a: I32Expr, b: I32Expr, c: I32Expr) => I32Expr): KernelI32
Simd.addF32(dst: F32Buffer, a: F32Buffer, b: F32Buffer): void
Simd.subF32(dst: F32Buffer, a: F32Buffer, b: F32Buffer): void
Simd.mulF32(dst: F32Buffer, a: F32Buffer, b: F32Buffer): void
Simd.divF32(dst: F32Buffer, a: F32Buffer, b: F32Buffer): void
Simd.sqrtF32(dst: F32Buffer, a: F32Buffer): void
Simd.absF32(dst: F32Buffer, a: F32Buffer): void
/** Equal lanes give -1, including opposite signed zeros. NaN gives 0. */
Simd.equalF32(dst: I32Buffer, a: F32Buffer, b: F32Buffer): void
/** Writes -1 for each true comparison and 0 otherwise. */
Simd.greaterThanF32(dst: I32Buffer, a: F32Buffer, b: F32Buffer): void
Simd.lessThanF32(dst: I32Buffer, a: F32Buffer, b: F32Buffer): void
/** Rounds a × b to f32, then adds c and rounds again. */
Simd.mulAddF32(dst: F32Buffer, a: F32Buffer, b: F32Buffer, c: F32Buffer): void
Simd.sumF32(source: F32Buffer): number
Simd.dotF32(a: F32Buffer, b: F32Buffer): number
Simd.minF32(source: F32Buffer): number
Simd.maxF32(source: F32Buffer): number
Simd.addF64(dst: F64Buffer, a: F64Buffer, b: F64Buffer): void
Simd.subF64(dst: F64Buffer, a: F64Buffer, b: F64Buffer): void
Simd.mulF64(dst: F64Buffer, a: F64Buffer, b: F64Buffer): void
Simd.divF64(dst: F64Buffer, a: F64Buffer, b: F64Buffer): void
Simd.sqrtF64(dst: F64Buffer, a: F64Buffer): void
Simd.absF64(dst: F64Buffer, a: F64Buffer): void
/** Equal lanes give -1n, including opposite signed zeros. NaN gives 0n. */
Simd.equalF64(dst: I64Buffer, a: F64Buffer, b: F64Buffer): void
Simd.greaterThanF64(dst: I64Buffer, a: F64Buffer, b: F64Buffer): void
Simd.lessThanF64(dst: I64Buffer, a: F64Buffer, b: F64Buffer): void
/** Each bit set in mask selects the corresponding bit of a, each clear bit that of b. */
Simd.selectF64(dst: F64Buffer, mask: I64Buffer, a: F64Buffer, b: F64Buffer): void
/** Rounds a × b to f64, then adds c and rounds again. */
Simd.mulAddF64(dst: F64Buffer, a: F64Buffer, b: F64Buffer, c: F64Buffer): void
Simd.sumF64(source: F64Buffer): number
Simd.dotF64(a: F64Buffer, b: F64Buffer): number
Simd.minF64(source: F64Buffer): number
Simd.maxF64(source: F64Buffer): number
/** Rounds a × b + c to f32 once, at the end. */
Simd.fmaF32(dst: F32Buffer, a: F32Buffer, b: F32Buffer, c: F32Buffer): void
/** Rounds a × b + c to f64 once, at the end. */
Simd.fmaF64(dst: F64Buffer, a: F64Buffer, b: F64Buffer, c: F64Buffer): void
Simd.addI32(dst: I32Buffer, a: I32Buffer, b: I32Buffer): void
Simd.subI32(dst: I32Buffer, a: I32Buffer, b: I32Buffer): void
Simd.equalI32(dst: I32Buffer, a: I32Buffer, b: I32Buffer): void
Simd.greaterThanI32(dst: I32Buffer, a: I32Buffer, b: I32Buffer): void
Simd.lessThanI32(dst: I32Buffer, a: I32Buffer, b: I32Buffer): void
/** Each bit set in mask selects the corresponding bit of a, each clear bit that of b. */
Simd.selectI32(dst: I32Buffer, mask: I32Buffer, a: I32Buffer, b: I32Buffer): void
Simd.shiftLeftI32(dst: I32Buffer, a: I32Buffer, bits: number): void
/** Arithmetic right shift by 0 to 31 bits. */
Simd.shiftRightI32(dst: I32Buffer, a: I32Buffer, bits: number): void
Simd.addSaturateU8(dst: U8Buffer, a: U8Buffer, b: U8Buffer): void
Simd.subSaturateU8(dst: U8Buffer, a: U8Buffer, b: U8Buffer): void
Simd.andU8(dst: U8Buffer, a: U8Buffer, b: U8Buffer): void
Simd.orU8(dst: U8Buffer, a: U8Buffer, b: U8Buffer): void
Simd.xorU8(dst: U8Buffer, a: U8Buffer, b: U8Buffer): void
/** (~a) & b. */
Simd.andNotU8(dst: U8Buffer, a: U8Buffer, b: U8Buffer): void
/** Each bit set in mask selects the corresponding bit of a, each clear bit that of b. */
Simd.selectF32(dst: F32Buffer, mask: I32Buffer, a: F32Buffer, b: F32Buffer): void
Simd.mulI32(dst: I32Buffer, a: I32Buffer, b: I32Buffer): void
/** In each 16-byte block, the mask's low nibble selects a byte. A set high bit writes zero. */
Simd.shuffleBytes(dst: U8Buffer, source: U8Buffer, mask: U8Buffer): void
```

## Behavior

- For element-wise operations, pass the destination first. The call writes into it and returns `void`. You can reuse an input as the destination. See [buffer types and range rules](simd-buffers.md).
- The call finishes before JavaScript continues, in the window or in a [worker](../guides/workers.md). The same native operations run with the JIT and [AOT](../guides/aot.md).
- Pass a whole batch in one call. For a few elements, the cost of crossing into the host and checking the ranges can exceed the cost of a JavaScript loop. Measure with the batch sizes your app uses.
- To combine operations in one call, define a [single-precision](simd-kernel-f32.md), [double-precision](simd-kernel-f64.md) or [signed integer](simd-kernel-i32.md) kernel. It can write one value per element or reduce the batch to one number. For a fixed gain, use `x.mul(2)`. For a gain that varies between calls, pass a number as the second input to `run()`.
- `F32` operations round to single precision and `F64` operations to double precision. `mulAddF32` and `mulAddF64` round the product before the addition. `fmaF32` and `fmaF64` compute the fused result with a single rounding.
- `I32` arithmetic wraps at 32 bits. Right shifts copy the sign bit. Both shifts take an integer from 0 to 31. `addSaturateU8` and `subSaturateU8` clamp to 0 through 255. `andNotU8` computes `(~a) & b`.
- Comparisons set every bit of a matching lane and clear every bit otherwise. For `F32` and `I32`, pass an `I32Buffer` for the mask. For `F64`, pass an `I64Buffer`. Integer comparisons are signed. Float comparisons with NaN are false, and positive and negative zero compare equal.
- `selectF32`, `selectF64` and `selectI32` take each bit from the first value where the mask bit is set and from the second value elsewhere. A comparison mask selects whole values. You can also supply your own mask to combine bits.
- `shuffleBytes` treats the source as independent 16-byte blocks. Each mask byte selects an index from 0 to 15 with its low four bits. A set high bit writes zero. This also applies to the two halves of an AVX2 vector.
- For a single number from a whole range, see [sums, dot products and extrema](simd-reductions.md).

## Examples

### Increase brightness without wrapping past white

```ts
import { Simd } from "skathi:intrinsics";

const gray = new Uint8Array([0, 100, 240, 255]);
const lift = new Uint8Array(gray.length).fill(20);
Simd.addSaturateU8(gray, gray, lift);
// gray holds [20, 120, 255, 255]
```

### Keep positive samples and replace the rest with zero

```ts
import { Simd } from "skathi:intrinsics";

const samples = new Float32Array([-1, 0.25, 0, 0.75]);
const zeros = new Float32Array(samples.length);
const mask = new Int32Array(samples.length);
Simd.greaterThanF32(mask, samples, zeros);
Simd.selectF32(samples, mask, samples, zeros);
// samples holds [0, 0.25, 0, 0.75]
```

### Replace missing readings with a fallback for each sensor

```ts
import { Simd } from "skathi:intrinsics";

const readings = Float64Array.of(3.75, NaN, 0);
const fallback = Float64Array.of(4, 2.5, 1);
const valid = new BigInt64Array(readings.length);
Simd.equalF64(valid, readings, readings); // [-1n, 0n, -1n]
Simd.selectF64(readings, valid, readings, fallback); // [3.75, 2.5, 0]
```

### Swap red and blue in four RGBA pixels

```ts
import { Simd } from "skathi:intrinsics";

const rgba = new Uint8Array([
  10, 20, 30, 255, 40, 50, 60, 255,
  70, 80, 90, 255, 100, 110, 120, 255,
]);
const order = new Uint8Array([
  2, 1, 0, 3, 6, 5, 4, 7,
  10, 9, 8, 11, 14, 13, 12, 15,
]);
Simd.shuffleBytes(rgba, rgba, order);
// The first pixel is now [30, 20, 10, 255].
```

## Related

- [F32Buffer, F64Buffer, I32Buffer, I64Buffer, U8Buffer](simd-buffers.md)
- [Simd.kernelF32()](simd-kernel-f32.md)
- [Simd.kernelF64()](simd-kernel-f64.md)
- [Simd.kernelI32()](simd-kernel-i32.md)
- [Simd reductions for F32 and F64](simd-reductions.md)
- [Instruction sets](instruction-sets.md)
