# NotificationReceipt

Source: https://skathi.land/std/app-notification-receipt/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { NotificationReceipt } from "skathi:app";

export interface NotificationReceipt {
    readonly id: string;
    readonly submittedActions: readonly string[];
    readonly omitted: readonly ("body" | "group" | "image")[];
}
```
