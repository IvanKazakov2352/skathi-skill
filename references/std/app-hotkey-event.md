# HotkeyEvent

> Every delivered "down" gets its "up", also when the bindings change, a capture starts or the hooks restart.

Source: https://skathi.land/std/app-hotkey-event/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { HotkeyEvent } from "skathi:app";

export interface HotkeyEvent {
    readonly id: string;
    readonly phase: "down" | "up";
    /** True on a release synthesized when the service cancels an active chord. */
    readonly cancelled?: true;
}
```
