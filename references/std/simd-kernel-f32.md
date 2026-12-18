# Simd.kernelF32()

> Describe a single-precision expression once and apply it to successive batches without allocating an array for each intermediate result.

Source: https://skathi.land/std/simd-kernel-f32/

- Kind: Function (skathi:intrinsics)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Simd, type KernelF32, type ReductionF32, type F32Expr, type MaskExpr } from "skathi:intrinsics";

Simd.kernelF32(build: (a: F32Expr, b: F32Expr, c: F32Expr) => F32ReductionExpr): ReductionF32
Simd.kernelF32(build: (a: F32Expr, b: F32Expr, c: F32Expr) => F32Expr): KernelF32

export interface KernelF32 {
    /** Pass inputs through the last one used. A scalar in b or c applies to every element of a. */
    run(dst: F32Buffer, a: F32Buffer, b?: F32Buffer | number, c?: F32Buffer | number): void;
}

export interface ReductionF32 {
    /** Pass only the inputs through the last one used. A scalar in b or c applies to every element of a. */
    run(a: F32Buffer, b?: F32Buffer | number, c?: F32Buffer | number): number;
}

export interface F32Expr {
    add(rhs: F32Expr | number): F32Expr;
    sub(rhs: F32Expr | number): F32Expr;
    mul(rhs: F32Expr | number): F32Expr;
    div(rhs: F32Expr | number): F32Expr;
    abs(): F32Expr;
    sqrt(): F32Expr;
    /** Rounds this × b + c once. */
    fma(b: F32Expr | number, c: F32Expr | number): F32Expr;
    equal(rhs: F32Expr | number): MaskExpr<F32Expr>;
    lessThan(rhs: F32Expr | number): MaskExpr<F32Expr>;
    greaterThan(rhs: F32Expr | number): MaskExpr<F32Expr>;
    sum(): F32ReductionExpr;
    min(): F32ReductionExpr;
    max(): F32ReductionExpr;
    /** Rounds each product to f32 before summing. */
    dot(rhs: F32Expr | number): F32ReductionExpr;
}

export interface MaskExpr<T extends F32Expr | F64Expr | I32Expr> {
    select(whenTrue: T | number, whenFalse: T | number): T;
}
```

Returns: A reusable `KernelF32` whose `run(dst, ...inputs)` writes to the destination, or a `ReductionF32` whose `run(...inputs)` returns a number.

## Behavior

- Use a synchronous function with up to three plain parameters. Write an expression or a block of local `const` bindings followed by a single `return`.
- Use a numeric literal as a method argument, including in comparisons, either choice of `select`, or `dot`. A leading `+` or `-` and a local `const` are allowed. Call methods on kernel expressions and return an expression or a reduction. A kernel can use up to 16 distinct constants, counted separately from its 64 operations.
- The first input to `run()` is a buffer that sets the batch length. For each of the next two inputs, pass a buffer of the same byte length or a number to use for every element. You can switch between them on each call. Supply inputs in order through the last one used, even if the kernel skips an earlier parameter.
- Both literals and scalar inputs to `run()` are rounded to single precision, preserving the sign of zero. They must be finite after rounding. For example, `1e40` is too large for f32. These restrictions apply only to scalars. Buffers can contain infinities and NaNs.
- Use `add`, `sub`, `mul`, `div`, `abs`, `sqrt` and `fma` for arithmetic. `x.mul(y).add(z)` rounds the product to single precision before adding. Use `x.fma(y, z)` for one rounding at the end. On x64 a generated loop with `fma` also needs FMA support.
- Call `equal`, `greaterThan` or `lessThan` to get a mask. Use `mask.select(whenTrue, whenFalse)` to choose a value for each element. Both expressions are evaluated. The selected value keeps its exact bits.
- All three comparisons are false when either operand is NaN. Positive and negative zero compare equal. For example, `x.equal(x).select(x, fallback)` replaces NaNs and preserves the sign of a zero.
- For one number per batch, end with `sum()`, `min()`, `max()` or `dot(rhs)`. Return the reduction directly or through a local `const`. Pass exactly the required inputs to `run()`. An extra destination is an error.
- The [float reduction rules](simd-reductions.md) apply. Sums use eight accumulators. `x.dot(y)` rounds each product to f32 before summing. The extrema propagate NaN and choose −0 for the minimum of mixed zeros or +0 for the maximum. Empty inputs give +0 for `sum` and `dot`, `Infinity` for `min` and `-Infinity` for `max`.
- Define the kernel once and reuse it across batches. In development the host calls the callback once to build a plan. The build can compile an inline callback without calling it. Use a named function only when the checker can see its definition.
- The compiler removes unused results and shares identical expressions. Common expressions such as a vector length or `x.sub(y).abs()` run in a single loop. The [usual buffer rules](simd-buffers.md) apply, including for the final partial vector.
- [AOT builds](../guides/aot.md#tight-loops) can generate a dedicated AVX2 loop on Windows x64 or a NEON loop on macOS arm64 for an inline expression. These loops broadcast scalars across vector lanes. The app and its workers share the code. Without a matching loop the host uses bounded temporary storage to process the plan in blocks.

## Examples

### Compute 2D lengths in place

```ts
import { Simd } from "skathi:intrinsics";

const magnitude = Simd.kernelF32((x, y) => {
  const squared = x.mul(x).add(y.mul(y));
  return squared.sqrt();
});
const xs = new Float32Array([3, 5, 8]);
const ys = new Float32Array([4, 12, 15]);
magnitude.run(xs, xs, ys); // xs holds [5, 13, 17]
```

### Apply a fixed gain and offset

```ts
import { Simd } from "skathi:intrinsics";

const scale = Simd.kernelF32((x) => {
  const offset = -0.5;
  return x.mul(2).add(offset);
});
const data = Float32Array.of(3, 8);
scale.run(data, data); // [5.5, 15.5]
```

### Switch between one gain per batch and one gain per sample

```ts
import { Simd } from "skathi:intrinsics";

const calibrate = Simd.kernelF32((x, gain, offset) => x.mul(gain).add(offset));
const data = Float32Array.of(3, 8);
const dst = new Float32Array(2);
calibrate.run(dst, data, 2, 0.5); // [6.5, 16.5]
calibrate.run(dst, data, Float32Array.of(2, 0.5), 1); // [7, 5]
```

### Weight the absolute errors and sum them in one call

```ts
import { Simd } from "skathi:intrinsics";

const weightedError = Simd.kernelF32((x, target, weight) => x.sub(target).abs().dot(weight));
const samples = Float32Array.of(5, -1, 6);
const targets = Float32Array.of(2, 1, 6);
const weights = Float32Array.of(0.5, 2, 4);
weightedError.run(samples, targets, weights); // 5.5
weightedError.run(samples, targets, 2); // 10
```

## Edge cases

- Call the factory directly or keep a `const` reference such as `const make = Simd.kernelF32` for reliable build checks. A property write in a loop or a `Reflect.set` that can fail may leave the factory unknown. The host validates every kernel it creates.
- `sk check` and the build check a call if it survives in the app or any worker. For example, an invalid call inside `if (__DEV__)` is ignored when the production bundles all remove it. If the checker cannot map a call back to its source, it keeps the diagnostic.
- [SK7002](../sk-check/sk7002.md) stops the build for captures, invalid constants, side effects, branches, loops, an unknown callback or operation, a wrong operand count or a kernel over either limit. Use a mask only with `select`. A kernel may have one reduction and must return it. Each reduction, including `dot`, counts as one operation.
- [SK7003](../sk-check/sk7003.md) stops the build when it can prove that `run()` has the wrong number of inputs, a scalar in a buffer slot, an invalid scalar value, incompatible types or unequal buffer sizes. Both checks run for JIT and AOT builds. Neither can be suppressed with `check.allow`.
- `TypeError` for an expression from another callback, an invalid return value, a missing input or an incompatible argument type. The host does not coerce strings or boxed numbers.
- `RangeError` for an invalid scalar value or a kernel with more than 64 operations or 16 distinct constants.

## Related

- [Simd](simd.md)
- [Simd.kernelF64()](simd-kernel-f64.md)
- [Simd.kernelI32()](simd-kernel-i32.md)
- [F32Buffer, F64Buffer, I32Buffer, I64Buffer, U8Buffer](simd-buffers.md)
- [Simd reductions for F32 and F64](simd-reductions.md)
