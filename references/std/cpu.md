# Cpu

> Reports the architecture and instruction sets available to this process.

Source: https://skathi.land/std/cpu/

- Kind: Object (skathi:intrinsics)
- Status in Skathi: Supported since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { Cpu } from "skathi:intrinsics";

/** The architecture of this process, including when it runs under emulation. */
readonly Cpu.arch: "x64" | "arm64"
readonly Cpu.features: ReadonlySet<CpuFeature>
Cpu.supports(feature: CpuFeature): boolean
```

## Behavior

- `Cpu.arch` is the process architecture, as in [`os.arch`](os.md). Under emulation the physical machine can have a different architecture.
- Each read of `Cpu.features` returns a fresh snapshot. To check a single feature, use `Cpu.supports("avx2")` or `Avx2.isSupported`. Both give the same answer for the life of the process.
- The official Windows and Linux x64 hosts [require x86-64-v3](../guides/packaging.md#cpu-requirements), which includes AVX2 and FMA. Check capabilities when targeting multiple architectures or custom hosts.

## Examples

### Record the available instruction sets

```ts
import { Cpu } from "skathi:intrinsics";

console.log(Cpu.arch, [...Cpu.features]);
console.log(Cpu.supports("sse4.1"));
```

## Edge cases

- `Cpu.supports()` returns false for an unknown feature name and throws `TypeError` for a non-string.

## Types

### CpuFeature

```ts
export type CpuFeature = "sse" | "sse2" | "sse3" | "ssse3" | "sse4.1" | "sse4.2" | "avx" | "avx2" | "fma" | "neon";
```

## Related

- [Instruction sets](instruction-sets.md)
- [Simd](simd.md)
- [os](os.md)
