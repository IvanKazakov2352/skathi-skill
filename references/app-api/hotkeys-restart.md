# appHotkeys.restart()

> Stops and starts the system hooks again, keeping the bindings: after a macOS Accessibility grant, or after a failure.

Source: https://skathi.land/app-api/hotkeys-restart/

- Kind: Method (Global hotkeys)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appHotkeys.restart(): boolean
```

Returns: `true` once the hooks are running again.

## Behavior

- Held chords get their `up` first, and a running capture is cancelled.
- It counts in `status().restarts`.

## Examples

### A retry button

```ts
import { appHotkeys } from "skathi:app";

export function retryHotkeys(): string | null {
  try {
    appHotkeys.restart();
    return null;
  } catch (error) {
    return error instanceof Error ? error.message : String(error);
  }
}
```

## Edge cases

- When the hooks cannot start (macOS without Accessibility, Linux), it throws an `Error` with the reason.

## Limitations

- On Linux, `available` is `false`: the hooks cannot start, `status().error` says so, and `captureOnce()` rejects with "hotkeys are not running".

## Related

- [appHotkeys.status()](hotkeys-status.md)
- [appHotkeys.requestAccessibility()](hotkeys-request-accessibility.md)
