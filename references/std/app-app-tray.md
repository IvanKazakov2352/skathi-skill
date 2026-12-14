# AppTray

Source: https://skathi.land/std/app-app-tray/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { AppTray } from "skathi:app";

export interface AppTray {
    /** Windows and macOS. Unsupported hosts throw NotSupportedError on set(options). */
    readonly available: boolean;
    /** Replace the complete tray model; null removes it. Native updates coalesce. */
    set(options: TrayOptions | null): void;
}
```
