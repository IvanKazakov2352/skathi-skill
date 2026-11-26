# appWindow.show()

> Shows the main window and brings it to the front, also after `hide()`.

Source: https://skathi.land/window-api/show/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.show(options?: { fade?: number }): void
```

Returns: `undefined`.

## Behavior

- Pass { fade: 180 } to show a hidden window at zero alpha and fade to its configured opacity over 180 ms. A new fade can reverse an active one.
- On a hidden window it shows the window, then activates it. On a shown window it activates it.
- It always raises the window, whatever `window.focus` says in `sk.config.json`. On macOS, it brings the app to the front as well.
- It cancels the 10 s fallback that shows a window started hidden with no tray icon.

## Examples

### Open the window from the tray icon

```ts
import { appTray, appWindow } from "skathi:app";

if (appTray.available) {
  appTray.set({
    icon: "assets/tray.png",
    tooltip: "Inbox",
    onClick: () => appWindow.show(),
    menu: [{ label: "Open Inbox", onSelect: () => appWindow.show() }, { type: "separator" }, { role: "quit" }],
  });
}
```

## Limitations

- On Linux under Wayland, `hide()` minimizes the window, and the compositor may only flag the window for attention instead of raising it.

## Related

- [appWindow.hide()](hide.md)
- [appTray](app-tray.md)
- [window.focus()](window-focus.md)
- [appWindow.isVisible()](is-visible.md)
