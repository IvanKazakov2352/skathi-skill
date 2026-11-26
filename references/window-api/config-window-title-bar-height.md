# window.titleBarHeight

> Sets the height of the title bar area the app draws, in CSS px.

Source: https://skathi.land/window-api/config-window-title-bar-height/

- Kind: Config option (Startup configuration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "titleBarHeight": number } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `titleBarHeight` (optional) | `number >= 0` | Height in CSS px. Default: ``32``. |

## Behavior

- It is the height of `env(titlebar-area-height)`, of `getTitlebarAreaRect()`, of the caption buttons from `titleBarOverlay` and of the host's temporary title bar strip.
- Change it at run time with `defineWindow({ titleBarHeight })` or `appWindow.setTitleBarOverlay({ height })`.

## Examples

### A taller title bar that holds tabs

```ts
{
  "window": { "titleBarHeight": 44, "titleBarOverlay": true }
}
```

## Limitations

- On macOS, automatic traffic light placement follows height changes. An explicit position takes precedence.

## Related

- [env(titlebar-area-*)](env-titlebar-area.md)
- [window.titleBarOverlay.height](config-window-title-bar-overlay-height.md)
- [navigator.windowControlsOverlay.getTitlebarAreaRect()](get-titlebar-area-rect.md)
