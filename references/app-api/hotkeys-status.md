# appHotkeys.status()

> Reports whether the system hooks are running, why not, and whether macOS Accessibility access is granted.

Source: https://skathi.land/app-api/hotkeys-status/

- Kind: Method (Global hotkeys)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appHotkeys.status(): HotkeyStatus

interface HotkeyStatus {
  readonly running: boolean;
  readonly platform: string; // "windows", "macos", "linux"
  readonly accessibilityGranted: boolean;
  readonly error: string | null;
  readonly restarts: number;
}
```

Returns: A fresh object on each call.

## Behavior

- `running` is `false` until the first `setBindings()` or `captureOnce()`.
- `error` is the last reason the hooks stopped or did not start, or `null`.
- `accessibilityGranted` is always `true` on Windows and `false` on Linux.
- `restarts` counts the successful `restart()` calls.

## Examples

### Tell the user why shortcuts do nothing

```ts
import { appHotkeys } from "skathi:app";

export function hotkeyProblem(): string | null {
  const status = appHotkeys.status();
  if (status.running) return null;
  if (status.platform === "macos" && !status.accessibilityGranted)
    return "Allow this app under Privacy & Security › Accessibility, then try again.";
  return status.error;
}
```

## Edge cases

- On macOS, the system can turn the event tap off later, for example when Accessibility access is revoked; `running` turns `false` and `error` says to restart.

## Related

- [appHotkeys.restart()](hotkeys-restart.md)
- [appHotkeys.requestAccessibility()](hotkeys-request-accessibility.md)
- [appHotkeys](app-hotkeys.md)
