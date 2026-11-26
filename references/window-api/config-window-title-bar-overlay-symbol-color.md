# window.titleBarOverlay.symbolColor

> Sets the color of the glyphs on the overlay buttons.

Source: https://skathi.land/window-api/config-window-title-bar-overlay-symbol-color/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: not planned, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "titleBarOverlay": { "symbolColor": "#rgb" | "#rrggbb" | "#rrggbbaa" } } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `symbolColor` (optional) | `string` | A hex color. Default: ``#000000e0` in the light theme, `#ffffffe0` in the dark one`. |

## Behavior

- Only hex colors are accepted: `#rgb`, `#rrggbb` or `#rrggbbaa`. Another form, such as a color name or `rgb()`, is refused with an advisory.
- The default follows the window's theme, `appWindow.theme` included.

## Examples

### Dark glyphs on a light title bar

```ts
{
  "window": { "titleBarOverlay": { "color": "#f3f3f3", "symbolColor": "#1b1b1b" } }
}
```

## Limitations

- On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable.

## Related

- [window.titleBarOverlay](config-window-title-bar-overlay.md)
- [window.titleBarOverlay.color](config-window-title-bar-overlay-color.md)
