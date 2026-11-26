# window.titleBarOverlay.color

> Sets the background color of the overlay buttons.

Source: https://skathi.land/window-api/config-window-title-bar-overlay-color/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: not planned, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "titleBarOverlay": { "color": "#rgb" | "#rrggbb" | "#rrggbbaa" } } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `color` (optional) | `string` | A hex color. Default: `transparent`. |

## Behavior

- Only hex colors are accepted: `#rgb`, `#rrggbb` or `#rrggbbaa`. Another form, such as a color name or `rgb()`, is refused with an advisory.

## Examples

### Buttons on a branded title bar

```ts
{
  "window": { "titleBarOverlay": { "color": "#0b5cad", "symbolColor": "#ffffff" } }
}
```

## Limitations

- On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable.

## Related

- [window.titleBarOverlay](config-window-title-bar-overlay.md)
- [window.titleBarOverlay.symbolColor](config-window-title-bar-overlay-symbol-color.md)
