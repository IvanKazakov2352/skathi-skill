# AppNotifications

Source: https://skathi.land/std/app-app-notifications/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { AppNotifications } from "skathi:app";

export interface AppNotifications {
    capabilities(): Promise<NotificationCapabilities>;
    /** Reusing an ID replaces the card. A receipt acknowledges native submission. */
    show(options: DesktopNotificationOptions): Promise<NotificationReceipt>;
    close(id: string): Promise<void>;
    /** Activations received before registration are delivered in arrival order. */
    setActivationHandler(handler: ((event: NotificationActivation) => void) | null): void;
}
```
