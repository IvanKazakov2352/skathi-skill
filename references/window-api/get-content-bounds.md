# appWindow.getContentBounds()

> Returns the position and size of the main window's client area in CSS px.

Source: https://skathi.land/window-api/get-content-bounds/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.getContentBounds(): SkWindowRect // { x, y, width, height }
```

Returns: A new `{ x, y, width, height }` object on each call.

## Behavior

- On Windows, it is the client area: the window without its frame.
- Like `getBounds()`, it reads the state of the last frame. It is reactive.

## Examples

### Attach the window size to a bug report

```ts
import { appWindow } from "skathi:app";

export function windowInfo() {
  const { width, height } = appWindow.getContentBounds();
  return {
    size: Math.round(width) + "x" + Math.round(height),
    scale: appWindow.scaleFactor,
    maximized: appWindow.isMaximized(),
  };
}
```

## Limitations

- On macOS, it is the whole window frame, title bar included, with `x` and `y` relative to the screen the window is on.
- On Linux under Wayland, the position is not reported reliably.

## Related

- [appWindow.getBounds()](get-bounds.md)
- [appWindow.setContentBounds()](set-content-bounds.md)
- [window.innerWidth / innerHeight](inner-width.md)
