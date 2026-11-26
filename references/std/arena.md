# Arena

> Hands out `NativeBuffer`s from larger chunks, and frees all of them in one `reset()`.

Source: https://skathi.land/std/arena/

- Kind: Class (skathi:memory)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.

## Syntax

```ts
import { Arena } from "skathi:memory";

new Arena(options?: { chunkSize?: number })

arena.alloc(byteLength: number, alignment?: number): NativeBuffer
readonly arena.used: number
arena.reset(): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options.chunkSize` (optional) | `number` | The memory the arena takes at a time. A buffer bigger than that gets a chunk of its own. Default: `65536`. |

## Behavior

- An arena is for buffers that live together and die together, such as those of one frame: uploads to the GPU, arguments for a C library, a decoder's scratch space.
- Each `alloc()` takes the next bytes of the current chunk, so it costs far less than `NativeBuffer.alloc()`. Freeing one buffer with `free()` detaches it, but its bytes are not reused before `reset()`.
- A chunk that a [`NativePointer`](native-pointer.md) or a call in progress still holds is not handed out again after `reset()`: the arena lets it go and takes a new one.
- The chunks stay with the arena between resets and go back when the arena is collected.
- The module is the same on every platform.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `alloc(byteLength, alignment?)` | Supported | 0.7.0 | A zeroed `NativeBuffer` at an address that is a multiple of `alignment`, 16 by default. |
| `used` | Supported | 0.7.0 | The bytes handed out since the last `reset()`. |
| `reset()` | Supported | 0.7.0 | Frees every buffer the arena handed out and starts over in the same chunks. |

## Examples

### Buffers for one frame

```ts
import { Arena } from "skathi:memory";

const frame = new Arena({ chunkSize: 1 << 20 });

export function draw(device: GPUDevice, vertices: GPUBuffer, points: Float32Array) {
  const staging = frame.alloc(points.byteLength);
  new Float32Array(staging.buffer).set(points);
  device.queue.writeBuffer(vertices, 0, staging.buffer);
  frame.reset();
}
```

## Edge cases

- `alloc()` throws a `RangeError` for a negative or fractional size or an alignment that is not a power of two up to 65536.

## Related

- [NativeBuffer](native-buffer.md)
