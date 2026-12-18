# FsGrant

Source: https://skathi.land/std/isolator-fs-grant/

- Kind: Type (skathi:isolator)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { FsGrant } from "skathi:isolator";

export interface FsGrant {
    /** Files or directory trees the isolate may read. */
    read?: readonly string[];
    /** Files or directory trees the isolate may modify, and read. */
    write?: readonly string[];
}
```
