# appWindow.setBounds()

> Moves or resizes the main window, frame included, in CSS px.

Source: https://skathi.land/window-api/set-bounds/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.setBounds(rect: Partial<SkWindowRect>, options?: { animate?: boolean | { duration?: number; easing?: "linear" | "ease-in" | "ease-out" | "ease-in-out" } }): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `rect.x` (optional) | `number` | Left edge of the outer window. |
| `rect.y` (optional) | `number` | Top edge of the outer window. |
| `rect.width` (optional) | `number` | Outer width. |
| `rect.height` (optional) | `number` | Outer height. |

Returns: `undefined`. A call the OS refuses changes nothing, without an error.

## Behavior

- A field that is missing or not a finite number keeps its current value, so `{ x, y }` moves without resizing.
- The window is neither raised nor activated.
- The size is kept at 1 px or more and within the work area.
- On Windows, the position is clamped into the work area of the monitor the new rectangle lands on, so the window can move to another monitor but not behind the taskbar.
- On macOS and Linux, the position is not clamped. On macOS, `x` and `y` are relative to the screen the window is on, as `getBounds()` reports them.
- An animated change lays out the content at each intermediate size. Use animate: true for 180 ms with ease-in-out, or provide duration in milliseconds and easing. Move and resize events reflect actual changes during the glide and at its final rectangle. A new bounds request replaces the running glide.

## Examples

### Dock the window to the right half of the screen

```ts
import { appWindow } from "skathi:app";

export function dockRight() {
  if (appWindow.isMaximized()) appWindow.unmaximize();
  appWindow.setBounds({
    x: screen.availLeft + screen.availWidth / 2,
    y: screen.availTop,
    width: screen.availWidth / 2,
    height: screen.availHeight,
  });
}
```

## Edge cases

- `getBounds()` can return the old geometry until the next frame.

## Limitations

- On Linux under Wayland, the compositor places the window: a position is ignored with an advisory, and a size still applies.

## Related

- [appWindow.getBounds()](get-bounds.md)
- [appWindow.setContentBounds()](set-content-bounds.md)
- [window.moveTo()](move-to.md)
- [appWindow.center()](center.md)
