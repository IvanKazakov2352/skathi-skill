# MemoryView

> Elements of one number type at a fixed stride, such as one attribute of interleaved vertices.

Source: https://skathi.land/std/memory-view/

- Kind: Class (skathi:memory)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. [Workers](../guides/workers.md)

## Syntax

```ts
import { MemoryView } from "skathi:memory";

class MemoryView {
  constructor(source: NativeBuffer | ArrayBuffer, layout: MemoryLayout);
  readonly length: number;
  /** Throws a `RangeError` outside `0 … length - 1`, and a `TypeError` once the memory is freed. */
  get(index: number): number;
  /** Converts `value` as a typed array of the type would. */
  set(index: number, value: number): void;
  /** Writes `values` to the elements from `start` on, in one call into the host. */
  copyFrom(values: ArrayLike<number>, start?: number): void;
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `source` | `NativeBuffer \| ArrayBuffer` | The memory the view reads and writes. |
| `layout` | `MemoryLayout` | The element type, where element 0 starts, the stride and the number of elements. See [MemoryLayout](memory-layout.md). |

## Behavior

- A typed array has no stride: it reads consecutive elements. A `MemoryView` steps `stride` bytes from one element to the next, which is how one field of an array of structs is laid out.
- Elements are little-endian, as the memory of every platform Skathi runs on is.
- `get()` and `set()` run in JS over a `DataView`: one element through the host would cost more than the read. `copyFrom()` is one host call however many values there are; use it for more than a few.
- For whole WGSL structs with their alignment rules, use the writers of [`skathi:gpu`](struct.md).
- The module is the same on every platform.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `length` | Supported | 0.7.0 | The number of elements. |
| `get(index)` | Supported | 0.7.0 | Element `index`. |
| `set(index, value)` | Supported | 0.7.0 | Writes element `index`, converted as a typed array of the type converts it: integers wrap, `f32` rounds. |
| `copyFrom(values, start?)` | Supported | 0.7.0 | Writes `values` to the elements from `start` (0 by default) on, in one call into the host. |

## Examples

### The texture coordinates of interleaved vertices

```ts
import { MemoryView, NativeBuffer } from "skathi:memory";

// { pos: vec3f, uv: vec2f }: 20 bytes a vertex, uv at byte 12.
const vertices = NativeBuffer.alloc(20 * 3);
const u = new MemoryView(vertices, { type: "f32", byteOffset: 12, stride: 20, length: 3 });
const v = new MemoryView(vertices, { type: "f32", byteOffset: 16, stride: 20, length: 3 });

u.copyFrom([0, 1, 0.5]);
v.copyFrom([0, 0, 1]);
v.get(2); // 1
```

## Edge cases

- The constructor throws a `TypeError` for a source that is not a `NativeBuffer` or an `ArrayBuffer`, or an unknown type; a `RangeError` for a stride smaller than the element or elements past the end of the source; and `InvalidStateError` for a freed `NativeBuffer`.
- `get()` and `set()` throw a `RangeError` for an index outside `0 … length - 1`. Once the memory is freed, both throw a `TypeError`.
- `copyFrom()` throws a `RangeError` when the values do not fit from `start`, and `InvalidStateError` once the memory is freed, even when converting a value is what freed it.

## Related

- [MemoryLayout](memory-layout.md)
- [NativeBuffer](native-buffer.md)
