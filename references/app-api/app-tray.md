# appTray

> Puts one icon with a menu in the Windows notification area or the macOS menu bar.

Source: https://skathi.land/app-api/app-tray/

- Kind: Property (Tray)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import { appTray } from "skathi:app";

appTray.available: boolean
appTray.set(options: TrayOptions | null): void
```

## Behavior

- An app has one tray icon. `set()` replaces its whole model (icon, tooltip, menu, click handler); `set(null)` removes it.
- Callbacks (`onClick`, a menu item's `onSelect`) run on the JS thread in a later frame, never inside the OS callback. A callback from a model that `set()` has since replaced does not run.
- A callback that throws is logged as an error and does not reach the app.
- A full reload removes the icon, so the code that creates it runs again. Quitting removes it.
- A window started hidden with no tray icon is shown after 10 s, so the app cannot become unreachable.
- It is not reactive in Vue or Svelte.

## Examples

### Keep a sync app in the tray

Without `icon`, the tray shows the app's own icon. `checked` does not toggle by itself: the item calls `set()` again with the new state.

```ts
import { appTray, appWindow } from "skathi:app";

let paused = false;

function renderTray(): void {
  appTray.set({
    tooltip: paused ? "Sync is paused" : "Sync is running",
    onClick: () => appWindow.show(),
    menu: [
      { label: "Open", default: true, onSelect: () => appWindow.show() },
      {
        label: "Pause sync",
        checked: paused,
        onSelect: () => {
          paused = !paused;
          renderTray();
        },
      },
      { type: "separator" },
      { role: "quit", label: "Quit Sync" },
    ],
  });
}

if (appTray.available) renderTray();
```

## Limitations

- On Linux, `appTray.available` is `false` and `set(options)` throws an `Error` named `NotSupportedError`.

## Related

- [appTray.set()](tray-set.md)
- [TrayOptions.icon](tray-icon.md)
- [TrayMenuItem](tray-menu.md)
- [appTray.available](tray-available.md)
