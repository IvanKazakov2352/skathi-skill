# HotkeyStatus

Source: https://skathi.land/std/app-hotkey-status/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { HotkeyStatus } from "skathi:app";

export interface HotkeyStatus {
    readonly running: boolean;
    readonly platform: string;
    /** macOS Accessibility access; always true on Windows. */
    readonly accessibilityGranted: boolean;
    readonly error: string | null;
    readonly restarts: number;
}
```
