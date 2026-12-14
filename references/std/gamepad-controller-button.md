# ControllerButton

Source: https://skathi.land/std/gamepad-controller-button/

- Kind: Type (skathi:gamepad)
- Status in Skathi: Declared in SDK
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: Not in a worker: importing it there stops the build. Use it on the page and send the worker what it needs. [Workers](../guides/workers.md)
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import type { ControllerButton } from "skathi:gamepad";

export type ControllerButton = SkKbdGamepadButton;
```
