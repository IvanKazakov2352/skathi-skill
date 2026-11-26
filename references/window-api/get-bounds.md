# appWindow.getBounds()

> Returns the position and size of the main window, frame included, in CSS px.

Source: https://skathi.land/window-api/get-bounds/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.getBounds(): SkWindowRect // { x, y, width, height }
```

Returns: A new `{ x, y, width, height }` object on each call.

## Behavior

- On Windows, it is the outer rectangle of the window divided by the window's display scale.
- It reads the state published at the last frame, so right after `setBounds()` or `maximize()` it can return the previous geometry until the next frame.
- It is reactive.

## Examples

### Remember the window size between launches

Writes to `localStorage` in `pagehide` reach disk. On Linux under Wayland, the position is not restored.

```ts
import { appWindow } from "skathi:app";

const saved = localStorage.getItem("window-bounds");
if (saved) appWindow.setBounds(JSON.parse(saved));

addEventListener("pagehide", () => {
  if (appWindow.isMaximized() || appWindow.isMinimized()) return;
  localStorage.setItem("window-bounds", JSON.stringify(appWindow.getBounds()));
});
```

## Edge cases

- On Windows, a minimized window reads a position near `-32000`, so do not save it while minimized.
- With monitors at different scales, the position on another monitor is divided by the current monitor's scale.

## Limitations

- On macOS and Linux, it equals the content bounds. On macOS, `x` and `y` are relative to the screen the window is on, and the frame includes the title bar.

## Related

- [appWindow.setBounds()](set-bounds.md)
- [appWindow.getContentBounds()](get-content-bounds.md)
- [window.screenX / screenY](screen-x.md)
- [window.outerWidth / outerHeight](outer-width.md)
