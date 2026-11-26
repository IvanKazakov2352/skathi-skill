# appWindow.restore()

> Brings a minimized or maximized main window back to its normal size.

Source: https://skathi.land/window-api/restore/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.restore(): void
```

Returns: `undefined`.

## Behavior

- The same call as `unmaximize()`: it leaves either state.
- It does not show a window hidden with `hide()`; call `show()`.
- The `restore` event means only that the window left the minimized state.

## Examples

### Come back when a download finishes

```ts
import { appWindow } from "skathi:app";

export function onDownloadDone(file: string) {
  if (appWindow.isMinimized()) appWindow.restore();
  appWindow.title = "Downloaded " + file;
}
```

## Limitations

- On Linux under Wayland, a minimized window is not known as minimized, so it is not restored.

## Related

- [appWindow.unmaximize()](unmaximize.md)
- [appWindow.minimize()](minimize.md)
- [appWindow.show()](show.md)
- [restore](event-restore.md)
