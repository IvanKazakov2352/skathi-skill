# window.titleBarOverlay

> Draws minimize, maximize and close buttons over the top-right of the app's own title bar.

Source: https://skathi.land/window-api/config-window-title-bar-overlay/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: not planned, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "titleBarOverlay": boolean | { "height"?: number, "color"?: string, "symbolColor"?: string } } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `height` (optional) | `number` | Sets `titleBarHeight`. |
| `color` (optional) | `string` | Background of the buttons, in hex. Default: `transparent`. |
| `symbolColor` (optional) | `string` | Color of the glyphs, in hex. Default: ``#000000e0` in the light theme, `#ffffffe0` in the dark one`. |

## Behavior

- `true` or an object installs three 46 px buttons. `false` or no value installs none.
- On Windows, the OS performs the actions, and hovering maximize opens the snap layouts flyout. On Linux, the host performs them.
- The buttons' width is taken out of `env(titlebar-area-width)` and of `getTitlebarAreaRect().width`.
- They are hidden in fullscreen and while minimized. The default glyph color and the hover colors of minimize and maximize follow the window's light or dark theme; close turns red.
- Under `titleBarStyle: "default"`, it is dropped.
- Like Electron's `titleBarOverlay`.

## Examples

### Native caption buttons on a dark title bar

```ts
{
  "window": {
    "titleBarStyle": "hidden",
    "titleBarOverlay": { "height": 36, "color": "#1f1f1f", "symbolColor": "#ffffff" }
  }
}
```

## Limitations

- On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable.

## Related

- [appWindow.setTitleBarOverlay()](set-title-bar-overlay.md)
- [window.titleBarOverlay.color](config-window-title-bar-overlay-color.md)
- [window.titleBarOverlay.symbolColor](config-window-title-bar-overlay-symbol-color.md)
- [--window-control](window-control.md)
