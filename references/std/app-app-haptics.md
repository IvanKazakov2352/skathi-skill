# AppHaptics

Source: https://skathi.land/std/app-app-haptics/

- Kind: Type (skathi:app)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)

## Syntax

```ts
import type { AppHaptics } from "skathi:app";

export interface AppHaptics {
    readonly supported: boolean;
    supportsPointer(pointerId: number): boolean;
    /** Currently advertised patterns, without playing a pulse. A pen can advertise textures before contact. */
    getSupportedPatterns(pointerId?: number): HapticPattern[];
    /** Resolve the element's CSS binding when an app-defined control reaches a gesture such as a guide snap. */
    trigger(element: Element, gesture: HapticTrigger, pointerId?: number): boolean;
    /** True if the window accepted the effect for immediate or frame-synchronized delivery. */
    perform(pattern: HapticPattern, options?: HapticOptions): boolean;
    /** Stop continuous feedback or cancel queued Windows feedback for this pointer. */
    stop(pointerId: number): boolean;
}
```
