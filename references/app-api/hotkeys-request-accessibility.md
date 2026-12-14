# appHotkeys.requestAccessibility()

> Shows the macOS prompt that sends the user to grant Accessibility access, which global hotkeys need there.

Source: https://skathi.land/app-api/hotkeys-request-accessibility/

- Kind: Method (Global hotkeys)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
appHotkeys.requestAccessibility(): boolean
```

Returns: Whether access is granted right now: always `true` on Windows, `false` on Linux.

## Behavior

- Call it from a user action, such as a button. The grant does not start the hooks: call `restart()` once `status().accessibilityGranted` is `true`.
- On Windows, nothing needs granting; it returns `true` and shows nothing.

## Examples

### Grant, then restart

```ts
import { appHotkeys } from "skathi:app";
import { sleep } from "skathi:time";

export async function enableGlobalShortcuts(): Promise<boolean> {
  if (appHotkeys.requestAccessibility()) return appHotkeys.restart();
  for (let i = 0; i < 60; i++) {
    await sleep(1000);
    if (appHotkeys.status().accessibilityGranted) return appHotkeys.restart();
  }
  return false;
}
```

## Limitations

- On Linux, `available` is `false`: the hooks cannot start, `status().error` says so, and `captureOnce()` rejects with "hotkeys are not running".

## Related

- [appHotkeys.status()](hotkeys-status.md)
- [appHotkeys.restart()](hotkeys-restart.md)
