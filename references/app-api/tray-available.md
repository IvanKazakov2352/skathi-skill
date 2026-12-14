# appTray.available

> Whether this platform has a tray: `true` on Windows and macOS, `false` on Linux.

Source: https://skathi.land/app-api/tray-available/

- Kind: Property (Tray)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
readonly appTray.available: boolean
```

## Behavior

- A constant for the build: it does not say whether an icon is shown, or whether the shell has a notification area right now.
- On Windows, an icon set before Explorer is up, or lost when Explorer restarts, is added again once the taskbar is back.

## Examples

### Offer hide-to-tray only where a tray exists

On Linux the close goes ahead, so the user is never left with a hidden window and no icon to bring it back.

```ts
import { appTray, appWindow } from "skathi:app";

appWindow.addEventListener("close-requested", (event) => {
  if (!appTray.available) return;
  event.preventDefault();
  appWindow.hide();
});
```

## Related

- [appTray](app-tray.md)
- [appTray.set()](tray-set.md)
