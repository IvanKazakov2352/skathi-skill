# Instruction sets

> Choose an explicit SSE, AVX, FMA or NEON implementation for an operation.

Source: https://skathi.land/std/instruction-sets/

- Kind: Namespace (skathi:intrinsics)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Avx2 } from "skathi:intrinsics";

readonly Avx2.isSupported: boolean

readonly Avx2.vectorBytes: 32

readonly Avx2.lanesF32: 8

readonly Avx2.lanesF64: 4

readonly Avx2.lanesI32: 8

readonly Avx2.lanesU8: 32

Avx2.addI32(dst: I32Buffer, a: I32Buffer, b: I32Buffer): void
```

## Behavior

- Import any instruction set on any platform. Read `isSupported` before using its methods. Use [`Simd`](simd.md) for automatic selection, including a scalar fallback.
- Every set has the properties shown for `Avx2`. The lane counts give the number of elements per vector. AVX, AVX2 and FMA use 32-byte vectors, the other sets 16. One call processes the entire range.
- In apps and workers, `sk build` can replace a direct check such as `Avx2.isSupported` or `Cpu.supports("avx2")` with a constant before [AOT compilation](../guides/aot.md). Use a named import, an aliased import or a module namespace, and a string literal for `Cpu.supports()`.
- The build uses the target host’s CPU requirements. It can fold guaranteed features to true and features of a different architecture to false. Optional features and builds without that host information keep runtime checks. `sk dev` checks the current process.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `Sse, Avx` | Supported | 0.13.0 | F32 arithmetic, comparisons, mulAddF32 and reductions. |
| `Sse2, Avx` | Supported | 0.13.0 | F64 arithmetic, comparisons, selectF64, mulAddF64 and reductions. |
| `Sse2, Avx2` | Supported | 0.13.0 | Integer addition, subtraction, comparisons and shifts, byte arithmetic and bitwise operations, selectF32 and selectI32. |
| `Sse41, Avx2` | Supported | 0.13.0 | mulI32. |
| `Ssse3, Avx2` | Supported | 0.13.0 | shuffleBytes. |
| `Fma` | Supported | 0.13.0 | fmaF32 and fmaF64. |
| `Sse3, Sse42` | Supported | 0.13.0 | Capability and vector width only. |
| `Neon` | Supported | 0.13.0 | All buffer operations and reductions on ARM64. |

## Examples

### Run an AVX2 implementation when supported

```ts
import { Avx2, Simd } from "skathi:intrinsics";

const counters = new Int32Array(1024);
const increments = new Int32Array(1024).fill(1);
if (Avx2.isSupported) {
  Avx2.addI32(counters, counters, increments);
} else {
  Simd.addI32(counters, counters, increments);
}
```

## Edge cases

- Calling a method of an unavailable set throws `NotSupportedError`.

## Related

- [Simd](simd.md)
- [Cpu](cpu.md)
- [F32Buffer, F64Buffer, I32Buffer, I64Buffer, U8Buffer](simd-buffers.md)
