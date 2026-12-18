# IsolateMemory

Source: https://skathi.land/std/isolator-isolate-memory/

- Kind: Type (skathi:isolator)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { IsolateMemory } from "skathi:isolator";

export interface IsolateMemory {
    heapSize: number;
    heapCapacity: number;
    external: number;
    /** Most recent helper process memory sample, in bytes. */
    process?: number;
    /** Bytes the pools granted to the isolate map. */
    shared: number;
}
```
