# appWindow.unmaximize()

> Restores a maximized main window to its previous size and position.

Source: https://skathi.land/window-api/unmaximize/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.unmaximize(): void
```

Returns: `undefined`.

## Behavior

- On a minimized window, it restores the window from minimized to its earlier state, which may be maximized.
- The `unmaximize` event follows.

## Examples

### Leave maximized before snapping to a saved size

```ts
import { appWindow } from "skathi:app";

export function applyLayout(rect: { x: number; y: number; width: number; height: number }) {
  if (appWindow.isMaximized()) appWindow.unmaximize();
  appWindow.setBounds(rect);
}
```

## Limitations

- On Linux under Wayland, a minimized window is not known as minimized, so it is not restored.

## Related

- [appWindow.maximize()](maximize.md)
- [appWindow.restore()](restore.md)
- [appWindow.toggleMaximize()](toggle-maximize.md)
- [unmaximize](event-unmaximize.md)
