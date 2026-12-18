# Simd reductions for F32 and F64

> Compute a sum, dot product, minimum or maximum over a whole range of single- or double-precision numbers.

Source: https://skathi.land/std/simd-reductions/

- Kind: Function (skathi:intrinsics)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Simd } from "skathi:intrinsics";

Simd.sumF32(source: F32Buffer): number

Simd.dotF32(a: F32Buffer, b: F32Buffer): number

Simd.minF32(source: F32Buffer): number

Simd.maxF32(source: F32Buffer): number

Simd.sumF64(source: F64Buffer): number

Simd.dotF64(a: F64Buffer, b: F64Buffer): number

Simd.minF64(source: F64Buffer): number

Simd.maxF64(source: F64Buffer): number
```

Returns: A single `number` with the precision of the input elements.

## Behavior

- `sumF32` uses eight accumulators, adding element `i` to accumulator `i % 8`. It combines pairs first four positions apart, then two, then one.
- `sumF64` adds element `i` to accumulator `i % 4`. Given four partial sums `a`, `b`, `c` and `d`, the result is `(a + c) + (b + d)`. Each precision has a fixed order across instruction sets and can give a different result from adding left to right.
- `dotF32` and `dotF64` round each product to the input precision before summing in the same order as `sumF32` and `sumF64`, respectively.
- The minimum and maximum return NaN if any input is NaN. For mixed zeros the minimum is −0 and the maximum is +0.
- To reduce the result of an expression, finish an [F32](simd-kernel-f32.md) or [F64](simd-kernel-f64.md) kernel with `sum()`, `min()`, `max()` or `dot(rhs)`. For example, `Simd.kernelF32((x, y) => x.sub(y).abs().sum())` totals the absolute differences without allocating an output array.

## Examples

### Compute the length of a vector

```ts
import { Simd } from "skathi:intrinsics";

const v = new Float32Array([3, 4]);
Math.sqrt(Simd.dotF32(v, v)); // 5
```

### See how the order of addition affects the sum

```ts
import { Simd } from "skathi:intrinsics";

const values = Float64Array.of(1e20, 1, -1e20, 2);
Simd.sumF64(values); // 3
values.reduce((sum, value) => sum + value, 0); // 2
```

## Edge cases

- For empty ranges, the sum and dot product are +0, the minimum is `Infinity` and the maximum is `-Infinity`.

## Related

- [Simd](simd.md)
- [F32Buffer, F64Buffer, I32Buffer, I64Buffer, U8Buffer](simd-buffers.md)
- [Simd.kernelF32()](simd-kernel-f32.md)
- [Simd.kernelF64()](simd-kernel-f64.md)
- [Simd.kernelI32()](simd-kernel-i32.md)
