# i64, u64

> Integers of 64 bits, signed and unsigned, as branded `bigint`s with the same functions as the smaller integer types.

Source: https://skathi.land/std/integer-types-64/

- Kind: Namespace (skathi:numeric)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { i64, u64 } from "skathi:numeric";

type u64 = bigint & { readonly __kind: "u64" }

u64(x: number | bigint): u64
u64.checked(x: number | bigint): u64
u64.saturating(x: number | bigint): u64

readonly u64.MIN: u64
readonly u64.MAX: u64
readonly u64.BITS: number

u64.add(a: u64, b: u64): u64
u64.sub(a: u64, b: u64): u64
u64.mul(a: u64, b: u64): u64
u64.div(a: u64, b: u64): u64
u64.rem(a: u64, b: u64): u64
u64.neg(a: u64): u64

u64.checkedAdd(a: u64, b: u64): u64 | null
u64.checkedSub(a: u64, b: u64): u64 | null
u64.checkedMul(a: u64, b: u64): u64 | null
u64.saturatingAdd(a: u64, b: u64): u64
u64.saturatingSub(a: u64, b: u64): u64
u64.saturatingMul(a: u64, b: u64): u64
u64.overflowingAdd(a: u64, b: u64): [u64, boolean]
u64.overflowingSub(a: u64, b: u64): [u64, boolean]
u64.overflowingMul(a: u64, b: u64): [u64, boolean]

u64.and(a: u64, b: u64): u64
u64.or(a: u64, b: u64): u64
u64.xor(a: u64, b: u64): u64
u64.not(a: u64): u64
u64.shl(a: u64, n: number): u64
u64.shr(a: u64, n: number): u64
u64.rotl(a: u64, n: number): u64
u64.rotr(a: u64, n: number): u64
u64.clz(a: u64): number
u64.ctz(a: u64): number
u64.popcount(a: u64): number

u64.lt(a: u64, b: u64): boolean
```

## Behavior

- The API is the one of the [smaller integer types](integer-types.md). The differences: values are `bigint`, and the three conversions take a `number` or a `bigint`.
- Conversion: `u64(x)` wraps, so `u64(-1)` is 18446744073709551615n and `i64(2n ** 63n)` is `i64.MIN`. A `number` loses its fraction first. `u64.checked(x)` throws for a value that is not a `u64`. `u64.saturating(x)` clamps, and takes `Infinity` and `-Infinity` to `MAX` and `MIN`.
- `add`, `sub`, `mul`, `div`, `rem` and `neg` wrap. `div` truncates toward zero. The `checked`, `saturating` and `overflowing` forms of `add`, `sub` and `mul` behave as they do for the smaller types.
- `shr` is arithmetic for `i64` and logical for `u64`. A shift or rotation count is a `number`, taken modulo 64.
- `clz`, `ctz` and `popcount` return a `number`. `u64.ctz(u64(0))` is 64.
- `MIN`, `MAX` are `bigint`s; `BITS` is the number 64.
- Values compare with the ordinary operators (`<`, `===`). `lt(a, b)` is there for symmetry.
- Operators on two values of one type are plain JavaScript: `a + b` for two `u64`s is a `bigint` and is not wrapped. Pass it through the type's function, `u64(a + b)`, or call `u64.add(a, b)`. Two different types in one operator, such as a `u8` and an `i32`, are an `sk check` error ([SK7001](../sk-check/sk7001.md)): convert one side first.
- `sk build` inlines the conversion of a `bigint`, `MIN`, `MAX`, `BITS`, `add`, `sub`, `mul`, `neg`, `and`, `or`, `xor`, `not` and `lt` in the files that import `skathi:numeric`, with the same result for every input: `u64.add(a, b)` becomes `BigInt.asUintN(64, a + b)`. In a .vue or .svelte component, in an app with a Vite config, and under `sk dev`, they stay calls.
- The brand is a compile-time check only. Passing a plain `number` where a `u8` is expected is a type error, and the way in is the type's function. At run time a value is an ordinary `number` or `bigint`, so it costs nothing to hold.
- The module is plain JavaScript and works the same on every platform.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `i64` | Supported | 0.7.0 | 64 bits, signed: -9223372036854775808n to 9223372036854775807n. Stored as `bigint`. Typed array: `BigInt64Array`. |
| `u64` | Supported | 0.7.0 | 64 bits, unsigned: 0n to 18446744073709551615n. Stored as `bigint`. Typed array: `BigUint64Array`. |

## Examples

### Wrap, check and rotate

```ts
import { i64, u64 } from "skathi:numeric";

u64.add(u64.MAX, u64(1)); // 0n: wraps
u64.checkedAdd(u64.MAX, u64(1)); // null
u64.overflowingMul(u64(1n << 63n), u64(2)); // [0n, true]
u64.rotl(u64(1n << 63n), 1); // 1n
i64.div(i64(-7), i64(2)); // -3n: truncates
u64.popcount(u64.MAX); // 64
```

### FNV-1a hash in 64 bits

```ts
import { u64 } from "skathi:numeric";

export function fnv1a64(bytes: Uint8Array): u64 {
  let hash = u64(0xcbf29ce484222325n);
  for (const byte of bytes) hash = u64.mul(u64.xor(hash, u64(byte)), u64(0x100000001b3n));
  return hash;
}

fnv1a64(new TextEncoder().encode("skathi")).toString(16); // "f0d49a4c3fccf451"
```

## Edge cases

- `checked(x)` throws a `RangeError` for a `number` that is not an integer and for a value outside `MIN` to `MAX`: `u64.checked: -1 is not an u64`.
- `div` and `rem` throw a `RangeError` for a zero divisor: `i64.div: division by zero`.
- `NaN` converts to 0n. `Infinity` converts to 0n with the function and to `MAX` with `saturating`.
- Mixing a plain `bigint` or a `number` into the arithmetic functions is a type error; convert with `u64(x)` first.

## Related

- [i8, i16, i32, u8, u16, u32](integer-types.md)
- [f16, f32](float-types.md)
- [CRC64](crc64.md)
- [StructLayout](struct-layout.md)
