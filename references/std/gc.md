# gc

> The JS engine's garbage collector: collect now, read the heap's figures, and hear when the system runs low on memory.

Source: https://skathi.land/std/gc/

- Kind: Object (skathi:runtime)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `gc` collects and measures the worker's own heap, and its `pressure` event fires as on the page. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/runtime/gc.rs)

## Syntax

```ts
import { gc } from "skathi:runtime";

/** Collects now, blocking the JS thread. Returns the milliseconds taken. */
gc.collect(options?: CollectOptions): number
gc.stats(): HeapStats
gc.onpressure(event: GcPressureEvent): void
gc.addEventListener<K extends keyof GarbageCollectorEvents>(type: K, listener: (event: GarbageCollectorEvents[K]) => void, options?: boolean | AddEventListenerOptions): void
gc.addEventListener(type: string, listener: EventListenerOrEventListenerObject | null, options?: boolean | AddEventListenerOptions): void
gc.removeEventListener<K extends keyof GarbageCollectorEvents>(type: K, listener: (event: GarbageCollectorEvents[K]) => void, options?: boolean | EventListenerOptions): void
gc.removeEventListener(type: string, listener: EventListenerOrEventListenerObject | null, options?: boolean | EventListenerOptions): void
gc.dispatchEvent(event: Event): boolean

interface GarbageCollectorEvents {
    pressure: GcPressureEvent;
}
```

## Behavior

- [`gc.collect()`](gc-collect.md) runs a collection now and, by default, hands the freed memory back to the OS. [`gc.stats()`](gc-stats.md) reads the heap's size and how many collections have run.
- `gc` is an `EventTarget`. Its `pressure` event fires when the OS says memory is running low. `event.level` is `"moderate"` or `"critical"`. `gc.onpressure` sets one handler, as `on` properties do on other event targets.
- Where the signal comes from: on Windows, the system's low-memory notification, which only has `"critical"`; on macOS, the memory pressure warning (`"moderate"`) and critical level (`"critical"`); on Linux, memory pressure stall information (PSI) in `/proc/pressure/memory`: some tasks stalled on memory for 150 ms in 2 s is `"moderate"`, all of them for 100 ms in 2 s is `"critical"`. A kernel without PSI, or one that refuses the watch to an unprivileged process, sends no events.
- A level is not sent again within 10 seconds, unless it rises from `"moderate"` to `"critical"`. While Windows stays low on memory, `"critical"` comes again every 10 seconds.
- On `"critical"`, the host itself runs a full collection and hands the freed memory back to the OS, as browsers do, after the listeners have run, so what they let go of is freed too. The app does not need to listen for that to happen.
- Events come on the app's event loop, in a hidden window too. A reload removes the page's listeners, its `onpressure` handler and the properties it put on `gc`.
- No permission is needed.

## Examples

### Drop caches when memory runs low

```ts
import { gc } from "skathi:runtime";

const thumbnails = new Map<string, ImageBitmap>();

gc.addEventListener("pressure", (event) => {
  for (const bitmap of thumbnails.values()) bitmap.close();
  thumbnails.clear();
  if (event.level === "moderate") gc.collect();
});
```

### Log the heap every minute in a long-running app

```ts
import { gc } from "skathi:runtime";

setInterval(() => {
  const { heapSize, objects, collections } = gc.stats();
  console.info(`heap ${(heapSize / 1_048_576).toFixed(1)} MB, ${objects} objects, ${collections.count} collections`);
}, 60_000);
```

## Types

### CollectOptions

```ts
export interface CollectOptions {
    /** `"young"` collects only what was allocated since the last collection. */
    mode?: "full" | "young";
    /** Hands the freed pages back to the OS; the default for `"full"`, not allowed with `"young"`. */
    release?: boolean;
    /** Also drops compiled code that is not running. */
    code?: boolean;
}
```

### HeapStats

```ts
export interface HeapStats {
    /** Bytes of the objects the last collection found alive, `extraMemory` included. */
    heapSize: number;
    /** Bytes the heap has reserved, `extraMemory` included. */
    heapCapacity: number;
    /** Bytes held outside the heap by JS objects: ArrayBuffers, big strings. */
    extraMemory: number;
    /** Objects the last collection found alive. */
    objects: number;
    /** Objects the host keeps alive. */
    protectedObjects: number;
    /** Since the app started, the engine's own collections included. */
    collections: {
        count: number;
        totalMs: number;
        /** 0 before the first. */
        lastMs: number;
        young: {
            count: number;
            totalMs: number;
        };
        full: {
            count: number;
            totalMs: number;
        };
    };
}
```

## Related

- [gc.collect()](gc-collect.md)
- [gc.stats()](gc-stats.md)
- [runtime.memoryUsage()](runtime-memory-usage.md)
