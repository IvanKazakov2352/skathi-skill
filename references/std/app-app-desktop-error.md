# AppDesktopError

> A desktop rejection: `name` is DOMException-style, `code` Node-style, `osError` the raw OS code.

Source: https://skathi.land/std/app-app-desktop-error/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { AppDesktopError } from "skathi:app";

export interface AppDesktopError extends Error {
    code?: string;
    osError?: number;
}
```
