# AppHotkeys

Source: https://skathi.land/std/app-app-hotkeys/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { AppHotkeys } from "skathi:app";

export interface AppHotkeys {
    /** Windows and macOS. */
    readonly available: boolean;
    /** Replaces every binding; false when nothing changed. The first call starts the system hooks. */
    setBindings(bindings: readonly HotkeyBinding[]): boolean;
    status(): HotkeyStatus;
    /** Shows the macOS Accessibility prompt; call it from a user action. */
    requestAccessibility(): boolean;
    restart(): boolean;
    /**
     * Records the next chord, finished when its keys are released. Rejects with
     * "hotkey capture cancelled" (Esc or cancelCapture), "hotkey capture timeout" or
     * "hotkey capture superseded".
     */
    captureOnce(): Promise<HotkeyChord>;
    cancelCapture(): void;
    onFired(listener: (event: HotkeyEvent) => void): () => void;
}
```
