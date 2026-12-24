# appWindow.corner

> Reads or sets the main window's corners: one of the system's by name, or a radius in CSS px.

Source: https://skathi.land/window-api/corner/

- Kind: Property (Main window)
- Status in Skathi: Partial since 0.15.0
- Platforms: Windows: partial, macOS: not planned, Linux: not planned
- New in 0.15: Arrived in 0.15.0.
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.corner: "system" | "none" | "small" | "round" | number
```

## Behavior

- The names are the corners Windows 11 draws itself, as for `<SkWindow corner>`: `system` is the default, `none` is square, `small` and `round` are about 4 and 8 px.
- A number cuts the whole window to that radius with a soft edge, every `<sk-layer>` and video included. The shadow and the thin border follow it, and it applies live, so it can be animated or tied to a setting. A radius is limited to half the window's shorter side.
- A maximized, snapped or fullscreen window is square whatever the value, and gets its radius back when it is restored.
- A click outside the cut corner of a resizable window still resizes it, as it does on the system's own corner.
- The initial value is `window.corner` from `sk.config.json`. It is reactive. It reads back what was asked for.

## Examples

### Match the window to the radius of its panels

```ts
import { appWindow } from "skathi:app";

appWindow.backdrop = "none";
appWindow.corner = 20;
```

## Limitations

- Windows 10, macOS and Linux keep the system's corners.
- A radius needs a `backdrop` of `transparent` or `none` and a hidden title bar: the system draws `mica`, `acrylic` and its own title bar over the whole frame. With those the window keeps the system's round corner and prints an advisory.
- The shadow stays the system's, which follows a corner of 8 px, and the space up to the radius is filled to match it. That suits the radius of a panel, about 20 to 30 px. With a much larger one, such as a pill, the shadow's square corners show.

## Related

- [window.corner](config-window-corner.md)
- [<SkWindow corner>](sk-window-corner.md)
- [appWindow.backdrop](backdrop.md)
