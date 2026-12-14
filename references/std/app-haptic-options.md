# HapticOptions

Source: https://skathi.land/std/app-haptic-options/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { HapticOptions } from "skathi:app";

export interface HapticOptions {
    pointerId?: number;
    when?: "now" | "next-frame";
    /** Play only the requested pattern, or try this one alternative if it is unavailable. */
    fallback?: HapticPattern | false;
}
```
