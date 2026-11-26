# window.titleBarFallback

> Draws a host title bar strip until the app paints its own drag region.

Source: https://skathi.land/window-api/config-window-title-bar-fallback/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "titleBarFallback": boolean } }
```

| Parameter | Type | Description |
| --- | --- | --- |
| `titleBarFallback` (optional) | `boolean` | Whether to draw the strip. Default: ``true``. |

## Behavior

- With `true`, the host draws a strip above the app that shows the current `document.title` and drags the window. It is `titleBarHeight` tall, 32 px by default. It goes away for good at the first frame in which the app paints an `app-region: drag` area.
- While the strip is shown, the Window Controls Overlay is not visible, `env(titlebar-area-*)` is undefined, `innerHeight` excludes the strip and `appWindow.chrome.contentInset.top` is its height.
- Its removal fires `geometrychange`.
- It is ignored, with an advisory, under `titleBarStyle: "default"`.

## Examples

### Turn the strip off for an app that always draws its title bar

Then `env(titlebar-area-height)` has its value from the first frame.

```ts
{
  "window": { "titleBarStyle": "hidden", "titleBarFallback": false }
}
```

## Related

- [window.titleBarStyle](config-window-title-bar-style.md)
- [app-region](app-region.md)
- [appWindow.chrome](chrome.md)
- [geometrychange](event-geometrychange.md)
