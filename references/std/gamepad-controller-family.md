# ControllerFamily

Source: https://skathi.land/std/gamepad-controller-family/

- Kind: Type (skathi:gamepad)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import type { ControllerFamily } from "skathi:gamepad";

export type ControllerFamily = Exclude<SkKbdGamepadLayout, "dualshock4">;
```
