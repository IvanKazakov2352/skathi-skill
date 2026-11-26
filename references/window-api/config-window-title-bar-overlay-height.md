# window.titleBarOverlay.height

> Sets the height of the overlay buttons and of the title bar area.

Source: https://skathi.land/window-api/config-window-title-bar-overlay-height/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: not planned, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "titleBarOverlay": { "height": number } } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `height` (optional) | `number >= 0` | Height in CSS px. Default: ``titleBarHeight`, `32``. |

## Behavior

- It sets `titleBarHeight`, and wins when both are given.

## Examples

### Match the buttons to a 40 px toolbar

```ts
{
  "window": { "titleBarOverlay": { "height": 40 } }
}
```

## Limitations

- On macOS the height repositions the native traffic lights. Custom button colours and host-drawn controls are unavailable.

## Related

- [window.titleBarOverlay](config-window-title-bar-overlay.md)
- [window.titleBarHeight](config-window-title-bar-height.md)
