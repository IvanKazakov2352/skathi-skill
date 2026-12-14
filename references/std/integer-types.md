# i8, i16, i32, u8, u16, u32

> Integers of 8, 16 and 32 bits, signed and unsigned, as branded `number`s with wrapping, checked, saturating and overflowing arithmetic.

Source: https://skathi.land/std/integer-types/

- Kind: Namespace (skathi:numeric)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { i8, i16, i32, u8, u16, u32 } from "skathi:numeric";

type u8 = number & { readonly __kind: "u8" }

u8(x: number): u8
u8.checked(x: number): u8
u8.saturating(x: number): u8

readonly u8.MIN: u8
readonly u8.MAX: u8
readonly u8.BITS: number

u8.add(a: u8, b: u8): u8
u8.sub(a: u8, b: u8): u8
u8.mul(a: u8, b: u8): u8
u8.div(a: u8, b: u8): u8
u8.rem(a: u8, b: u8): u8
u8.neg(a: u8): u8

u8.checkedAdd(a: u8, b: u8): u8 | null
u8.checkedSub(a: u8, b: u8): u8 | null
u8.checkedMul(a: u8, b: u8): u8 | null
u8.saturatingAdd(a: u8, b: u8): u8
u8.saturatingSub(a: u8, b: u8): u8
u8.saturatingMul(a: u8, b: u8): u8
u8.overflowingAdd(a: u8, b: u8): [u8, boolean]
u8.overflowingSub(a: u8, b: u8): [u8, boolean]
u8.overflowingMul(a: u8, b: u8): [u8, boolean]

u8.and(a: u8, b: u8): u8
u8.or(a: u8, b: u8): u8
u8.xor(a: u8, b: u8): u8
u8.not(a: u8): u8
u8.shl(a: u8, n: number): u8
u8.shr(a: u8, n: number): u8
u8.rotl(a: u8, n: number): u8
u8.rotr(a: u8, n: number): u8
u8.clz(a: u8): number
u8.ctz(a: u8): number
u8.popcount(a: u8): number

u8.lt(a: u8, b: u8): boolean
```

## Behavior

- Each type is a function and a namespace. The six types share one API; the signatures above use `u8`.
- Conversion: `u8(x)` wraps as a cast does in Rust or C, so `u8(257)` is 1, `u8(-1)` is 255 and `i8(200)` is -56. A fraction is dropped. `u8.checked(x)` throws for a value that is not a `u8`. `u8.saturating(x)` drops the fraction and clamps to `MIN` and `MAX`.
- Constants: `MIN`, `MAX` and `BITS`.
- `add`, `sub`, `mul`, `div`, `rem` and `neg` wrap. `mul` is exact for 32 bits: `u32.mul(u32(0xffffffff), u32(2))` is 4294967294.
- `div` truncates toward zero: `i32.div(i32(-7), i32(2))` is -3. `rem` has the sign of the dividend.
- `checkedAdd`, `checkedSub` and `checkedMul` return `null` on overflow. `saturatingAdd`, `saturatingSub` and `saturatingMul` clamp. `overflowingAdd`, `overflowingSub` and `overflowingMul` return `[value, overflowed]` with the wrapped value.
- Bits: `and`, `or`, `xor`, `not`, `shl`, `shr`, `rotl`, `rotr`, `clz`, `ctz`, `popcount`. `shr` is arithmetic for the signed types and logical for the unsigned ones. A shift or rotation count is taken modulo `BITS`.
- `clz` and `ctz` count within the type's width: `u8.clz(u8(1))` is 7, and `u8.ctz(u8(0))` is 8.
- Values compare with the ordinary operators (`<`, `===`). `lt(a, b)` is there for symmetry.
- Operators on two values of one type are plain JavaScript: `a + b` for two `i32`s is a `number` and is not wrapped. Pass it through the type's function, `i32(a + b)`, or call `i32.add(a, b)`. Two different types in one operator, such as a `u8` and an `i32`, are an `sk check` error ([SK7001](../sk-check/sk7001.md)): convert one side first.
- `sk build` inlines the conversion, `MIN`, `MAX`, `BITS`, `add`, `sub`, `mul`, `neg`, `and`, `or`, `xor`, `not`, `shl`, `shr`, `clz` and `lt` in the files that import `skathi:numeric`, with the same result for every input: `i32.add(a, b)` becomes `(a + b) | 0`. In a .vue or .svelte component, in an app with a Vite config, and under `sk dev`, they stay calls.
- The brand is a compile-time check only. Passing a plain `number` where a `u8` is expected is a type error, and the way in is the type's function. At run time a value is an ordinary `number` or `bigint`, so it costs nothing to hold.
- The module is plain JavaScript and works the same on every platform.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `i8` | Supported | 0.7.0 | 8 bits, signed: -128 to 127. Stored as `number`. Typed array: `Int8Array`. |
| `u8` | Supported | 0.7.0 | 8 bits, unsigned: 0 to 255. Stored as `number`. Typed array: `Uint8Array`. |
| `i16` | Supported | 0.7.0 | 16 bits, signed: -32768 to 32767. Stored as `number`. Typed array: `Int16Array`. |
| `u16` | Supported | 0.7.0 | 16 bits, unsigned: 0 to 65535. Stored as `number`. Typed array: `Uint16Array`. |
| `i32` | Supported | 0.7.0 | 32 bits, signed: -2147483648 to 2147483647. Stored as `number`. Typed array: `Int32Array`. |
| `u32` | Supported | 0.7.0 | 32 bits, unsigned: 0 to 4294967295. Stored as `number`. Typed array: `Uint32Array`. |

## Examples

### Four ways to add past the maximum

```ts
import { i32, u8, u32 } from "skathi:numeric";

const a = u8(250);
u8.add(a, u8(10)); // 4: wraps
u8.checkedAdd(a, u8(10)); // null
u8.saturatingAdd(a, u8(10)); // 255
u8.overflowingAdd(a, u8(10)); // [4, true]

u32.mul(u32(0xffffffff), u32(2)); // 4294967294, exact
i32.div(i32(-7), i32(2)); // -3: truncates
```

### FNV-1a hash in 32 bits

```ts
import { u32 } from "skathi:numeric";

export function fnv1a(bytes: Uint8Array): u32 {
  let hash = u32(2166136261);
  for (const byte of bytes) hash = u32.mul(u32.xor(hash, u32(byte)), u32(16777619));
  return hash;
}

fnv1a(new TextEncoder().encode("skathi")); // 4079123825
```

### Accept a value from outside

```ts
import { u8 } from "skathi:numeric";

u8(257); // 1: wraps
u8.saturating(300); // 255
u8.saturating(-5); // 0

export function parseLevel(input: string): u8 | null {
  try {
    return u8.checked(Number(input));
  } catch {
    return null;
  }
}
```

## Edge cases

- `checked(x)` throws a `RangeError` when `x` is not an integer or is outside `MIN` to `MAX`: `u8.checked: 300 is not an u8`. `NaN` and a fraction throw too.
- `div` and `rem` throw a `RangeError` for a zero divisor: `i32.div: division by zero`.
- `NaN` converts to 0, with the function and with `saturating`. `Infinity` converts to 0 with the function and clamps with `saturating`.
- `i8.div(i8.MIN, i8(-1))` and `i8.neg(i8.MIN)` wrap back to `MIN`.

## Related

- [i64, u64](integer-types-64.md)
- [f16, f32](float-types.md)
- [BinaryReader](binary-reader.md)
- [BinaryWriter](binary-writer.md)
