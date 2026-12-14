# f16, f32

> Half and single precision floats as branded `number`s that round to their width after every step.

Source: https://skathi.land/std/float-types/

- Kind: Namespace (skathi:numeric)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { f16, f32 } from "skathi:numeric";

type f32 = number & { readonly __kind: "f32" }
type f64 = number

f32(x: number): f32
f32.add(a: f32, b: f32): f32
f32.sub(a: f32, b: f32): f32
f32.mul(a: f32, b: f32): f32
f32.div(a: f32, b: f32): f32
f32.fma(a: f32, b: f32, c: f32): f32
```

## Behavior

- Each type is a function and a namespace. `f16` and `f32` share one API; the signatures above use `f32`.
- `f32(x)` rounds to the nearest `f32`, as `Math.fround` does. `f16(x)` rounds to the nearest `f16`, as `Math.f16round` does.
- `add`, `sub`, `mul` and `div` compute the result and round it to the type. A chain of them gives what the same chain gives in a language with native floats of that width.
- `fma(a, b, c)` is `a * b + c`, rounded once at the end.
- `f64` is exported as a type only. It is an alias of `number`.
- Operators on two values of one type are plain JavaScript: `a + b` for two `f32`s is a `number` and is not rounded. Pass it through the type's function, `f32(a + b)`, or call `f32.add(a, b)`. Two different types in one operator, such as a `u8` and an `i32`, are an `sk check` error ([SK7001](../sk-check/sk7001.md)): convert one side first.
- `sk build` inlines the conversion, `add`, `sub`, `mul`, `div` and `fma` in the files that import `skathi:numeric`, with the same result for every input: `f32.add(a, b)` becomes `Math.fround(a + b)`. In a .vue or .svelte component, in an app with a Vite config, and under `sk dev`, they stay calls.
- The brand is a compile-time check only. Passing a plain `number` where a `u8` is expected is a type error, and the way in is the type's function. At run time a value is an ordinary `number` or `bigint`, so it costs nothing to hold.
- The module is plain JavaScript and works the same on every platform.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `f16` | Supported | 0.7.0 | IEEE 754 half precision. Stored as `number`. Typed array: `Float16Array`. |
| `f32` | Supported | 0.7.0 | IEEE 754 single precision. Stored as `number`. Typed array: `Float32Array`. |

## Examples

### Match the arithmetic of a Float32Array

```ts
import { f32 } from "skathi:numeric";

f32(0.1); // 0.10000000149011612
f32.add(f32(0.1), f32(0.2)); // 0.30000001192092896, which is f32(0.3)
f32.add(f32(16777216), f32(1)); // 16777216: 16777217 is not an f32
f32.fma(f32(1.5), f32(2), f32(0.25)); // 3.25
```

### Half precision

```ts
import { f16 } from "skathi:numeric";

f16(0.1); // 0.0999755859375
f16.add(f16(2048), f16(1)); // 2048: 2049 is not an f16
f16(65536); // Infinity
```

## Edge cases

- A value beyond the type's range rounds to `Infinity` or `-Infinity`: `f16(65536)` and `f32(1e40)` are `Infinity`.
- `div` by zero does not throw. It gives `Infinity`, `-Infinity` or `NaN`, as `/` does.

## Related

- [i8, i16, i32, u8, u16, u32](integer-types.md)
- [i64, u64](integer-types-64.md)
- [BinaryReader](binary-reader.md)
