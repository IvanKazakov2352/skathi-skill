# HotkeyButton

> Device 0 is the keyboard, device 1 the mouse (1 left, 2 right, 3 middle, 4 and 5 the side buttons).

Source: https://skathi.land/std/app-hotkey-button/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { HotkeyButton } from "skathi:app";

export interface HotkeyButton {
    readonly device: number;
    /** A Windows virtual-key code on every platform, or 0x10000 | scan code for keys a VK cannot tell apart. */
    readonly code: number;
}
```
