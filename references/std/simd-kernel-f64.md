# Simd.kernelF64()

> Apply a reusable expression to a batch with the same double precision as JavaScript numbers.

Source: https://skathi.land/std/simd-kernel-f64/

- Kind: Function (skathi:intrinsics)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Simd, type KernelF64, type ReductionF64, type F64Expr, type MaskExpr } from "skathi:intrinsics";

Simd.kernelF64(build: (a: F64Expr, b: F64Expr, c: F64Expr) => F64ReductionExpr): ReductionF64
Simd.kernelF64(build: (a: F64Expr, b: F64Expr, c: F64Expr) => F64Expr): KernelF64

export interface KernelF64 {
    /** Pass inputs through the last one used. A scalar in b or c applies to every element of a. */
    run(dst: F64Buffer, a: F64Buffer, b?: F64Buffer | number, c?: F64Buffer | number): void;
}

export interface ReductionF64 {
    /** Pass only the inputs through the last one used. A scalar in b or c applies to every element of a. */
    run(a: F64Buffer, b?: F64Buffer | number, c?: F64Buffer | number): number;
}

export interface F64Expr {
    add(rhs: F64Expr | number): F64Expr;
    sub(rhs: F64Expr | number): F64Expr;
    mul(rhs: F64Expr | number): F64Expr;
    div(rhs: F64Expr | number): F64Expr;
    abs(): F64Expr;
    sqrt(): F64Expr;
    /** Rounds this × b + c once. */
    fma(b: F64Expr | number, c: F64Expr | number): F64Expr;
    equal(rhs: F64Expr | number): MaskExpr<F64Expr>;
    lessThan(rhs: F64Expr | number): MaskExpr<F64Expr>;
    greaterThan(rhs: F64Expr | number): MaskExpr<F64Expr>;
    sum(): F64ReductionExpr;
    min(): F64ReductionExpr;
    max(): F64ReductionExpr;
    /** Rounds each product to f64 before summing. */
    dot(rhs: F64Expr | number): F64ReductionExpr;
}

export interface MaskExpr<T extends F32Expr | F64Expr | I32Expr> {
    select(whenTrue: T | number, whenFalse: T | number): T;
}
```

Returns: A reusable `KernelF64` whose `run(dst, ...inputs)` writes to the destination, or a `ReductionF64` whose `run(...inputs)` returns a number.

## Behavior

- Use a synchronous function with up to three plain parameters. Write an expression or a block of local `const` bindings followed by a single `return`.
- Use a numeric literal as a method argument, including in comparisons, either choice of `select`, or `dot`. A leading `+` or `-` and a local `const` are allowed. Call methods on kernel expressions and return an expression or a reduction. A kernel can use up to 16 distinct constants, counted separately from its 64 operations.
- The first input to `run()` is a buffer that sets the batch length. For each of the next two inputs, pass a buffer of the same byte length or a number to use for every element. You can switch between them on each call. Supply inputs in order through the last one used, even if the kernel skips an earlier parameter.
- Use a `Float64Array` or a [`NativeBuffer`](native-buffer.md) with eight bytes per element. Both numeric literals and scalar inputs to `run()` must be finite JavaScript numbers. They keep their full precision and the sign of zero. Buffers can also contain infinities and NaNs.
- Use `add`, `sub`, `mul`, `div`, `abs`, `sqrt` and `fma` for arithmetic. In `x.mul(y).add(z)` the product rounds to double precision before the addition. In `x.fma(y, z)` the result rounds once at the end. On x64 a generated loop with `fma` also needs FMA support.
- Call `equal`, `greaterThan` or `lessThan` to get a mask. Use `mask.select(whenTrue, whenFalse)` to choose a value for each element. Both expressions are evaluated. The selected value keeps its exact bits.
- All three comparisons are false when either operand is NaN. Positive and negative zero compare equal. For example, `x.equal(x).select(x, fallback)` replaces NaNs and preserves the sign of a zero.
- For one number per batch, end with `sum()`, `min()`, `max()` or `dot(rhs)`. Return the reduction directly or through a local `const`. Pass exactly the required inputs to `run()`. An extra destination is an error.
- The [double-precision reduction rules](simd-reductions.md) use four accumulators. `x.dot(y)` rounds each product to f64 before summing. The extrema propagate NaN and choose −0 for the minimum of mixed zeros or +0 for the maximum. Empty inputs give +0 for `sum` and `dot`, `Infinity` for `min` and `-Infinity` for `max`.
- Define the kernel once and reuse it across batches. In development the host calls the callback once to build a plan. The build can compile an inline callback without calling it. Use a named function only when the checker can see its definition.
- The compiler removes unused results and shares identical expressions. Common expressions such as a vector length or `x.sub(y).abs()` run in a single loop. The [usual buffer rules](simd-buffers.md) apply, including for the final partial vector.
- [AOT builds](../guides/aot.md#tight-loops) can generate a dedicated AVX2 loop on Windows x64 or a NEON loop on macOS arm64 for an inline expression. These loops broadcast scalars across vector lanes. The app and its workers share the code. Without a matching loop the host uses bounded temporary storage to process the plan in blocks.
- Each AVX2 vector holds four doubles and each NEON vector holds two. Use [`kernelF32`](simd-kernel-f32.md) when single precision is sufficient and you want to halve the buffer size.

## Examples

### Convert timestamps in milliseconds to elapsed microseconds

```ts
import { Simd } from "skathi:intrinsics";

const elapsed = Simd.kernelF64((t, origin) => t.sub(origin).mul(1_000));
const start = 1_700_000_000_000;
const times = Float64Array.of(start, start + 0.125, start + 1.5);
elapsed.run(times, times, start); // [0, 125, 1500]
```

### Sum positive readings with individual or shared weights

```ts
import { Simd } from "skathi:intrinsics";

const weighted = Simd.kernelF64((value, weight) => {
  const positive = value.greaterThan(0).select(value, 0);
  return positive.dot(weight);
});
const values = Float64Array.of(1.25, NaN, -2, 4.5);
weighted.run(values, Float64Array.of(0.5, 1, 1, 2)); // 9.625
weighted.run(values, 2); // 11.5
```

### Recover the rounding error of a product

```ts
import { Simd } from "skathi:intrinsics";

const residual = Simd.kernelF64((x) => {
  const rounded = x.mul(x);
  return x.fma(x, rounded.mul(-1));
});
const x = Float64Array.of(134_217_729);
residual.run(x, x); // [1]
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
- [Simd.kernelF32()](simd-kernel-f32.md)
- [Simd.kernelI32()](simd-kernel-i32.md)
- [F32Buffer, F64Buffer, I32Buffer, I64Buffer, U8Buffer](simd-buffers.md)
- [Simd reductions for F32 and F64](simd-reductions.md)
