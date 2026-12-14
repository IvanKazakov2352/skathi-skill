# runtime.memoryUsage()

> How much memory the app uses, in bytes, in the shape of Node's `process.memoryUsage()`.

Source: https://skathi.land/std/runtime-memory-usage/

- Kind: Function (skathi:runtime)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `gc` collects and measures the worker's own heap, and its `pressure` event fires as on the page. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/runtime.rs)

## Syntax

```ts
import { runtime } from "skathi:runtime";

runtime.memoryUsage(): MemoryUsage

interface MemoryUsage {
  rss: number        // the process's resident memory
  heapTotal: number  // the JS heap, reserved
  heapUsed: number   // the JS heap, in use
  external: number   // held outside the JS heap by JS objects
  arrayBuffers: number  // the ArrayBuffer part of external
}
```

Returns: A new object with the five numbers, read when it is called.

## Behavior

- `rss` is the process's resident memory as the OS counts it: the working set on Windows, the resident size of the task on macOS, and the resident pages in `/proc/self/statm` on Linux. It covers everything in the process: the JS heap, the renderer, decoded images, fonts and native libraries.
- `heapTotal` and `heapUsed` are the JS heap, `external` the memory JS objects hold outside it: the bytes of ArrayBuffers and of large strings. As in Node, `heapTotal` and `heapUsed` leave `external` out. `arrayBuffers` is the part of `external` held by ArrayBuffers and SharedArrayBuffers.
- The figures come from the same counts as [`gc.stats()`](gc-stats.md), which counts `extraMemory` in `heapSize` and `heapCapacity`.
- Reading it is cheap enough to poll and does not collect. `heapUsed` is what the last collection found alive, so it moves when the engine collects, not with each allocation.

## Examples

### Show "memory used" in a settings page

```ts
import { runtime } from "skathi:runtime";
import { DataSize } from "skathi:units";

export function memoryText(): string {
  const { rss } = runtime.memoryUsage();
  return `Memory used: ${DataSize.bytes(rss).format()}`;
}
```

## Related

- [gc.stats()](gc-stats.md)
- [gc](gc.md)
- [runtime](runtime.md)
