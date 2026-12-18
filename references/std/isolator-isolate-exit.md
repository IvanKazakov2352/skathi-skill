# IsolateExit

Source: https://skathi.land/std/isolator-isolate-exit/

- Kind: Type (skathi:isolator)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { IsolateExit } from "skathi:isolator";

export interface IsolateExit {
    reason: "closed" | "terminated" | "timeout" | "memory" | "crashed";
    /** The VM thread still held its slot and partition when the exit was reported. */
    lingering?: boolean;
    /** Helper exit status at Max. A Unix signal is reported as its negative number. */
    exitCode?: number;
    /** Present when the host could not persist the last partition writes. */
    storageError?: string;
}
```
