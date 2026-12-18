# Simd.kernelI32()

> Transform a batch of signed 32-bit integers or reduce it to one integer.

Source: https://skathi.land/std/simd-kernel-i32/

- Kind: Function (skathi:intrinsics)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Simd, type KernelI32, type ReductionI32, type I32Expr, type MaskExpr } from "skathi:intrinsics";

Simd.kernelI32(build: (a: I32Expr, b: I32Expr, c: I32Expr) => I32ReductionExpr): ReductionI32
Simd.kernelI32(build: (a: I32Expr, b: I32Expr, c: I32Expr) => I32Expr): KernelI32

export interface KernelI32 {
    /** Pass inputs through the last one used. A scalar in b or c applies to every element of a. */
    run(dst: I32Buffer, a: I32Buffer, b?: I32Buffer | number, c?: I32Buffer | number): void;
}

export interface ReductionI32 {
    /** Pass only the inputs through the last one used. A scalar in b or c applies to every element of a. */
    run(a: I32Buffer, b?: I32Buffer | number, c?: I32Buffer | number): number;
}

export interface I32Expr {
    add(rhs: I32Expr | number): I32Expr;
    sub(rhs: I32Expr | number): I32Expr;
    mul(rhs: I32Expr | number): I32Expr;
    equal(rhs: I32Expr | number): MaskExpr<I32Expr>;
    lessThan(rhs: I32Expr | number): MaskExpr<I32Expr>;
    greaterThan(rhs: I32Expr | number): MaskExpr<I32Expr>;
    sum(): I32ReductionExpr;
    min(): I32ReductionExpr;
    max(): I32ReductionExpr;
    /** Products and sums wrap to signed 32 bits. */
    dot(rhs: I32Expr | number): I32ReductionExpr;
}

export interface MaskExpr<T extends F32Expr | F64Expr | I32Expr> {
    select(whenTrue: T | number, whenFalse: T | number): T;
}
```

Returns: A reusable `KernelI32` whose `run(dst, ...inputs)` writes to the destination, or a `ReductionI32` whose `run(...inputs)` returns a signed 32-bit integer.

## Behavior

- Use a synchronous function with up to three plain parameters. Write an expression or a block of local `const` bindings followed by a single `return`.
- Use a numeric literal as a method argument, including in comparisons, either choice of `select`, or `dot`. A leading `+` or `-` and a local `const` are allowed. Call methods on kernel expressions and return an expression or a reduction. A kernel can use up to 16 distinct constants, counted separately from its 64 operations.
- The first input to `run()` is a buffer that sets the batch length. For each of the next two inputs, pass a buffer of the same byte length or a number to use for every element. You can switch between them on each call. Supply inputs in order through the last one used, even if the kernel skips an earlier parameter.
- Literals and scalar inputs to `run()` must be integers from −2147483648 through 2147483647. The host checks this range before any arithmetic.
- Each `add`, `sub` and `mul` keeps the low 32 bits of the result. Multiplication has the same behavior as `Math.imul`. Comparisons use signed values, including after an overflow.
- Call `equal`, `greaterThan` or `lessThan` to get a mask. Use `mask.select(whenTrue, whenFalse)` to choose a value for each element. Both expressions are evaluated. The selected value keeps its exact bits.
- For one number per batch, end with `sum()`, `min()`, `max()` or `dot(rhs)`. Return the reduction directly or through a local `const`. Pass exactly the required inputs to `run()`. An extra destination is an error.
- Every sum and product in `sum` and `dot` wraps to 32 bits. The extrema compare signed values. On empty inputs, `sum` and `dot` return 0, `min` returns 2147483647 and `max` returns −2147483648.
- Pass an `Int32Array` or a [`NativeBuffer`](native-buffer.md) for each range. The [buffer rules](simd-buffers.md) allow an input to double as the destination.
- Define the kernel once and reuse it across batches. In development the host calls the callback once to build a plan. The build can compile an inline callback without calling it. Use a named function only when the checker can see its definition.
- [AOT builds](../guides/aot.md#tight-loops) can generate a dedicated AVX2 loop on Windows x64 or a NEON loop on macOS arm64 for an inline expression. These loops broadcast scalars across vector lanes. The app and its workers share the code. Without a matching loop the host uses bounded temporary storage to process the plan in blocks.

## Examples

### Clamp readings to individual lower and upper limits

```ts
import { Simd } from "skathi:intrinsics";

const clamp = Simd.kernelI32((x, low, high) => {
  const raised = x.lessThan(low).select(low, x);
  return raised.greaterThan(high).select(high, raised);
});
const readings = Int32Array.of(-12, 4, 25);
const low = Int32Array.of(-10, 0, 5);
const high = Int32Array.of(10, 12, 20);
clamp.run(readings, readings, low, high); // [-10, 4, 20]
clamp.run(readings, readings, -5, 5); // [-5, 4, 5]
```

### Compare a product after 32-bit wrapping

```ts
import { Simd } from "skathi:intrinsics";

const positiveProduct = Simd.kernelI32((x, y) => {
  const product = x.mul(y);
  return product.greaterThan(0).select(product, 0);
});
const x = Int32Array.of(7, 0x7fff_ffff);
const y = Int32Array.of(3, 2);
positiveProduct.run(x, x, y); // [21, 0] because the second product wraps to -2
```

### Find the highest adjusted score

```ts
import { Simd } from "skathi:intrinsics";

const best = Simd.kernelI32((score, bonus) => score.add(bonus).max());
const scores = Int32Array.of(-8, 0x7fff_ffff, 4);
const bonuses = Int32Array.of(4, 1, 3);
best.run(scores, bonuses); // 7 because the second sum wraps to -2147483648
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
- [Simd.kernelF64()](simd-kernel-f64.md)
- [F32Buffer, F64Buffer, I32Buffer, I64Buffer, U8Buffer](simd-buffers.md)
