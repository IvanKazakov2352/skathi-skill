# appWindow.setTitleBarOverlay()

> Installs, restyles or removes the minimize, maximize and close buttons the host draws over the title bar.

Source: https://skathi.land/window-api/set-title-bar-overlay/

- Kind: Method (Title bar and chrome)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.setTitleBarOverlay(overlay: boolean | null | { height?: number; color?: string; symbolColor?: string }): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `overlay` | `boolean \| null \| object` | `false` or `null` removes the buttons. `true` installs them with the default colors. An object installs or updates them. |
| `overlay.height` (optional) | `number` | Sets the title bar height. |
| `overlay.color` (optional) | `string` | Background of the buttons, in hex. |
| `overlay.symbolColor` (optional) | `string` | Color of the glyphs, in hex. |

Returns: `undefined`.

## Behavior

- It applies at once; read `appWindow.chrome.hostControls` right after.
- `true` resets custom colors to the defaults.
- A color in another form than hex prints an advisory and is ignored. A number or a string as the argument is ignored without a warning.
- `geometrychange` fires when the buttons appear or disappear.
- Like Electron's `win.setTitleBarOverlay()`.

## Examples

### Recolor the caption buttons with the theme

```ts
import { appWindow } from "skathi:app";

const dark = matchMedia("(prefers-color-scheme: dark)");
const paint = () =>
  appWindow.setTitleBarOverlay({
    color: dark.matches ? "#202020" : "#f3f3f3",
    symbolColor: dark.matches ? "#ffffff" : "#1b1b1b",
  });
dark.addEventListener("change", paint);
paint();
```

## Edge cases

- Under `titleBarStyle: "default"`, installing the buttons is refused with an advisory.

## Limitations

- On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable.

## Related

- [window.titleBarOverlay](config-window-title-bar-overlay.md)
- [appWindow.chrome](chrome.md)
- [geometrychange](event-geometrychange.md)
