# appWindow.setContentBounds()

> Moves or resizes the main window so its client area has the given rectangle, in CSS px.

Source: https://skathi.land/window-api/set-content-bounds/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.setContentBounds(rect: Partial<SkWindowRect>): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `rect.x` (optional) | `number` | Left edge of the client area. |
| `rect.y` (optional) | `number` | Top edge of the client area. |
| `rect.width` (optional) | `number` | Client width. |
| `rect.height` (optional) | `number` | Client height. |

Returns: `undefined`.

## Behavior

- The size is applied asynchronously by the OS, so read it back on the next `resize` event.
- Clamping is the same as for `setBounds()`.

## Examples

### Fit the window to a fixed-size game canvas

The 32 px make room for a custom title bar above the canvas.

```ts
import { appWindow } from "skathi:app";

export function fitTo(canvas: HTMLCanvasElement) {
  appWindow.setContentBounds({ width: canvas.width, height: canvas.height + 32 });
}
```

## Limitations

- On Linux under Wayland, the compositor places the window: a position is ignored with an advisory, and a size still applies.

## Related

- [appWindow.setBounds()](set-bounds.md)
- [appWindow.getContentBounds()](get-content-bounds.md)
- [window.resizeTo()](resize-to.md)
