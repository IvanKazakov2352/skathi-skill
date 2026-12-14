# MemoryLayout

> Where the elements of a `MemoryView` are and what type they have.

Source: https://skathi.land/std/memory-layout/

- Kind: Type (skathi:memory)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import type { Element, MemoryLayout } from "skathi:memory";

type Element = "u8" | "i8" | "u16" | "i16" | "u32" | "i32" | "f32" | "f64"
interface MemoryLayout {
  type: Element
  byteOffset?: number   // default: 0
  stride?: number       // default: the size of the type
  length: number
}
```

## Behavior

- `byteOffset` is where element 0 starts; `stride` is the distance in bytes from one element to the next, at least the size of the type. Neither has to be aligned.
- The elements must fit the source: `byteOffset + (length - 1) × stride + size` bytes at most.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `u8` | Supported | 0.7.0 | 1 byte, unsigned. |
| `i8` | Supported | 0.7.0 | 1 byte, signed. |
| `u16` | Supported | 0.7.0 | 2 bytes, unsigned. |
| `i16` | Supported | 0.7.0 | 2 bytes, signed. |
| `u32` | Supported | 0.7.0 | 4 bytes, unsigned. |
| `i32` | Supported | 0.7.0 | 4 bytes, signed. |
| `f32` | Supported | 0.7.0 | 4 bytes, IEEE 754 single precision. |
| `f64` | Supported | 0.7.0 | 8 bytes, IEEE 754 double precision. |

## Types

### Element

```ts
// `skathi:memory`: native memory JS uses without a copy and frees when it says so. The host
// installs `NativeBuffer` and `Arena`; `MemoryView` is JS because its per-element `get` and `set`
// cost less over a `DataView` than a call into the host would.
export type Element = "u8" | "i8" | "u16" | "i16" | "u32" | "i32" | "f32" | "f64";
```

## Related

- [MemoryView](memory-view.md)
