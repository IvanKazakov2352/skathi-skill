# NotificationCapabilities

Source: https://skathi.land/std/app-notification-capabilities/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { NotificationCapabilities } from "skathi:app";

export interface NotificationCapabilities {
    readonly available: boolean;
    readonly management: "none" | "session" | "application";
    readonly activation: "none" | "running" | "relaunch";
    readonly maxActions: number;
    readonly silent: boolean;
    readonly inlineReply: boolean;
    readonly image: boolean;
    readonly grouping: boolean;
}
```
