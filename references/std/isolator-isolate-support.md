# IsolateSupport

Source: https://skathi.land/std/isolator-isolate-support/

- Kind: Type (skathi:isolator)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { IsolateSupport } from "skathi:isolator";

export interface IsolateSupport {
    available: boolean;
    reason?: string;
    jit: boolean;
    wasm: boolean;
    memoryLimit: "hard" | "polled" | "soft" | "none";
    taskTime: boolean;
    /** The level can be granted SharedPool objects. */
    shared: boolean;
}
```
