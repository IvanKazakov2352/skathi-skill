# HotkeyBinding

Source: https://skathi.land/std/app-hotkey-binding/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { HotkeyBinding } from "skathi:app";

export interface HotkeyBinding {
    /** Unique, at most 128 bytes. */
    readonly id: string;
    readonly chord: HotkeyChord;
    /** Consume the keys that complete the chord, so the focused app does not see them. */
    readonly suppress?: boolean;
    /** Minimum time between two down edges, at most 60000. */
    readonly triggerCooldownMs?: number;
}
```
