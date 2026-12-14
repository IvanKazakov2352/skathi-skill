# gc.collect()

> Runs a garbage collection now and hands the freed memory back to the OS.

Source: https://skathi.land/std/gc-collect/

- Kind: Function (skathi:runtime)
- Status in Skathi: Supported since 0.11.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `gc` collects and measures the worker's own heap, and its `pressure` event fires as on the page. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/runtime/gc.rs)

## Syntax

```ts
import { gc } from "skathi:runtime";

gc.collect(options?: CollectOptions): number

interface CollectOptions {
  mode?: "full" | "young"  // default "full"
  release?: boolean        // default true for "full"
  code?: boolean           // default false
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options.mode` (optional) | `"full" \| "young"` | `"full"` collects the whole heap. `"young"` collects only the objects made since the last collection: quicker, and it frees less. Default: `"full"`. |
| `options.release` (optional) | `boolean` | Hands the freed pages back to the OS. The collection then runs twice, so that what the first one's finalizers let go of is freed too. Default: `true for "full"`. |
| `options.code` (optional) | `boolean` | Also drops the compiled code of functions that are not running. Each compiles again the next time it is called. Default: `false`. |

Returns: The milliseconds the collection took.

## Behavior

- The call is synchronous and blocks the JS thread for the time it returns: a few milliseconds for a small heap, more for a large one. Call it at a moment nobody waits on the app, such as after closing a document or when a window is hidden, not while it animates.
- The engine collects by itself as the app allocates, and the host runs a releasing collection when the app has been in the background for a while. `collect()` is for the moment the app knows it has just let go of a lot.
- Only what nothing refers to any more is freed. Drop the references first: clear the caches, the maps and the listeners that hold the objects.
- `code: true` frees more, and costs time later as functions compile again. The function that calls `collect()` is running, so the code is dropped when the current task ends, and the host collects again then; the milliseconds returned do not include that part.

## Examples

### Give the memory back after closing a document

```ts
import { gc } from "skathi:runtime";

export function closeDocument(tabs: Map<string, unknown>, id: string): void {
  tabs.delete(id);
  requestIdleCallback(() => {
    const ms = gc.collect();
    console.debug(`collected in ${ms.toFixed(1)} ms`);
  });
}
```

### Check in a test that a view is released

```ts
import { gc } from "skathi:runtime";
import { sleep } from "skathi:time";

export async function isReleased(open: () => object, close: () => void): Promise<boolean> {
  const ref = new WeakRef(open());
  close();
  await sleep(0); // a WeakRef holds its object until the current task ends
  gc.collect({ release: false });
  return ref.deref() === undefined;
}
```

## Edge cases

- `mode: "young"` with `release: true` or `code: true` throws a `TypeError`: a young collection hands nothing back to the OS.
- `release: false` with `code: true` throws a `TypeError`: dropping code releases memory.
- A `mode` other than `"full"` or `"young"` throws a `TypeError`.

## Related

- [gc](gc.md)
- [gc.stats()](gc-stats.md)
- [runtime.memoryUsage()](runtime-memory-usage.md)
