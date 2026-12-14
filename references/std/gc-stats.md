# gc.stats()

> The JS heap's size, its object counts, and the collections that have run.

Source: https://skathi.land/std/gc-stats/

- Kind: Function (skathi:runtime)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `gc` collects and measures the worker's own heap, and its `pressure` event fires as on the page. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/runtime/gc.rs)

## Syntax

```ts
import { gc } from "skathi:runtime";

gc.stats(): HeapStats

interface HeapStats {
  heapSize: number          // bytes the last collection found alive, extraMemory included
  heapCapacity: number      // bytes the heap has reserved, extraMemory included
  extraMemory: number       // bytes held outside the heap by JS objects
  objects: number           // objects the last collection found alive
  protectedObjects: number  // objects the host keeps alive
  collections: {
    count: number
    totalMs: number
    lastMs: number
    young: { count: number; totalMs: number }
    full: { count: number; totalMs: number }
  }
}
```

Returns: A new object, read when it is called. Reading is cheap enough to poll and does not collect.

## Behavior

- `extraMemory` is memory JS objects hold outside the heap: the bytes of ArrayBuffers and typed arrays, and of large strings. JavaScriptCore counts it in `heapSize` and `heapCapacity`, so a 64 MB `ArrayBuffer` adds 64 MB to all three.
- `heapSize` and `objects` are what the last collection found alive, so objects made since then count only from the next collection on, and it can be close to `extraMemory` before the first. To find a leak, compare the figures after [`gc.collect()`](gc-collect.md).
- `collections` counts every collection since the app started: the engine's own, the host's and those of `gc.collect()`. `young` are the collections of new objects only, `full` those of the whole heap. `lastMs` is the time the last one took, 0 before the first; `totalMs` adds them up.
- A collection's time runs from its start to its end. Some of it runs on the engine's own threads while JS goes on.
- `performance.memory` gives Chrome's three figures from the same counts, without `extraMemory`.

## Examples

### Measure what an operation leaves behind

```ts
import { gc } from "skathi:runtime";

export async function retained(operation: () => Promise<void>): Promise<number> {
  gc.collect({ release: false });
  const before = gc.stats().heapSize;
  await operation();
  gc.collect({ release: false });
  return gc.stats().heapSize - before;
}
```

## Related

- [gc](gc.md)
- [gc.collect()](gc-collect.md)
- [runtime.memoryUsage()](runtime-memory-usage.md)
