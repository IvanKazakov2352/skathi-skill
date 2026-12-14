# AppFiles

> Files, directory entries and handles granted by the desktop host.

Source: https://skathi.land/std/app-app-files/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { AppFiles } from "skathi:app";

export interface AppFiles {
    /** Absolute disk path. Script-created files and the virtual root have no path. */
    getPathForFile(fileOrEntryOrHandle: object): string | null;
}
```
