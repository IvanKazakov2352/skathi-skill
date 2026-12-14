# TrayOptions

Source: https://skathi.land/std/app-tray-options/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { TrayOptions } from "skathi:app";

export interface TrayOptions {
    /** Packaged asset or data URL, or RGBA pixels. SVG assets/data URLs are template icons. */
    readonly icon?: string | TrayPixels;
    readonly tooltip?: string;
    readonly menu?: readonly TrayMenuEntry[];
    /** Without a callback a primary click opens the menu. */
    readonly onClick?: () => void;
}
```
