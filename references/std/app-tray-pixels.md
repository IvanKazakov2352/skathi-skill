# TrayPixels

> A small straight-RGBA icon. Pixels are copied synchronously by set().

Source: https://skathi.land/std/app-tray-pixels/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { TrayPixels } from "skathi:app";

export interface TrayPixels {
    readonly width: number;
    readonly height: number;
    readonly data: Uint8Array | Uint8ClampedArray;
    /** Draw the alpha mask in the taskbar foreground colour (a menu-bar template image on macOS). */
    readonly template?: boolean;
}
```
