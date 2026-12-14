# TrayMenuItem

Source: https://skathi.land/std/app-tray-menu-item/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { TrayMenuItem } from "skathi:app";

export type TrayMenuItem = {
    readonly type: "separator";
} | {
    readonly label: string;
    readonly disabled?: boolean;
    readonly checked?: boolean;
    readonly default?: boolean;
    readonly onSelect?: () => void;
} | {
    readonly label: string;
    readonly disabled?: boolean;
    readonly submenu: readonly TrayMenuEntry[];
} | {
    readonly role: "quit";
    readonly label?: string;
    readonly disabled?: boolean;
};
```
