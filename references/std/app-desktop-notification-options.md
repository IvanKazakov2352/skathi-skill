# DesktopNotificationOptions

Source: https://skathi.land/std/app-desktop-notification-options/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { DesktopNotificationOptions } from "skathi:app";

export interface DesktopNotificationOptions {
    title: string;
    body?: string;
    id?: string;
    group?: {
        id: string;
        label: string;
    };
    image?: {
        asset: string;
    } | {
        png: Uint8Array;
    };
    sound?: "default" | "silent";
    actions?: readonly NotificationAction[];
}
```
