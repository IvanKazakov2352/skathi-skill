# IsolateLimits

Source: https://skathi.land/std/isolator-isolate-limits/

- Kind: Type (skathi:isolator)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { IsolateLimits } from "skathi:isolator";

export interface IsolateLimits {
    /** Bytes of VM heap at Moderate, or total helper process memory at Max. */
    memory?: number;
    /** Milliseconds to wait for a process helper to start. Defaults to two minutes. */
    startTime?: number;
    taskTime?: number;
    /** Bytes the granted pools may map together. Defaults to 128 MiB, up to 1 GiB. */
    shared?: number;
}
```
