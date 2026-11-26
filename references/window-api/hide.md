# appWindow.hide()

> Hides the main window and its taskbar button while the app keeps running.

Source: https://skathi.land/window-api/hide/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.hide(options?: { fade?: number }): void
```

Returns: `undefined`.

## Behavior

- `document.hidden` becomes `true`, `isVisible()` returns `false` and `visibilitychange` fires. No `minimize` event fires.
- Pass { fade: 180 } to fade out over 180 ms before hiding. Wayland falls back to its ordinary hide behavior.
- Call `show()` to bring the window back.
- Like Electron's `win.hide()`.

## Examples

### Hide to the tray instead of closing

Pair it with a tray icon whose click calls `appWindow.show()`, and a `role: "quit"` menu item to quit.

```ts
import { appTray, appWindow } from "skathi:app";

appWindow.addEventListener("close-requested", (e) => {
  if (!appTray.available) return;
  e.preventDefault();
  appWindow.hide();
});
```

## Limitations

- On Linux under Wayland, it minimizes the window instead. The window stays in the taskbar, `isVisible()` stays `true` and no event fires.

## Related

- [appWindow.show()](show.md)
- [close-requested](event-close-requested.md)
- [appTray](app-tray.md)
- [appWindow.isVisible()](is-visible.md)
- [document.visibilityState / hidden](document-visibility-state.md)
