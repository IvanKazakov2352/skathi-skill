# appWindow.maximize()

> Maximizes the main window to fill the work area of its monitor.

Source: https://skathi.land/window-api/maximize/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.maximize(): void
```

Returns: `undefined`.

## Behavior

- Calling it on a maximized window does nothing. The `maximize` event and a `geometrychange` follow.
- On macOS, it zooms the window, and maximized means zoomed.
- On Windows, a call before the window is first shown, such as at the top of the app's entry module, makes the first show maximized.
- A maximized window that enters and leaves fullscreen comes back maximized.

## Examples

### Open maximized on the first launch

Run it at the top of the entry module, before the first frame, so the window appears maximized.

```ts
import { appWindow } from "skathi:app";

if (!localStorage.getItem("launched")) {
  appWindow.maximize();
  localStorage.setItem("launched", "1");
}
```

## Related

- [appWindow.unmaximize()](unmaximize.md)
- [appWindow.toggleMaximize()](toggle-maximize.md)
- [appWindow.isMaximized()](is-maximized.md)
- [maximize](event-maximize.md)
