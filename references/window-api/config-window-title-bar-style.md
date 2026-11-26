# window.titleBarStyle

> Chooses whether the app draws its own title bar or the OS draws one.

Source: https://skathi.land/window-api/config-window-title-bar-style/

- Kind: Config option (Startup configuration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
{ "window": { "titleBarStyle": "hidden" | "default" | "hiddenInset" } }
```

## Behavior

- It is read once when the window opens; a change needs a restart.
- `"hidden"`: `display-mode` is `window-controls-overlay`, and `app-region` and `--window-control` are live.
- `"default"`: `display-mode` is `standalone`, `titleBarFallback` is off, and `app-region`, `--window-control` and `setTitleBarOverlay()` do nothing, with advisories.
- An unknown value prints an advisory and keeps `"hidden"`.
- On macOS, with `"hidden"`, the traffic lights are centered in `titleBarHeight`, and the window drags by the app's `app-region` areas, not by the strip where the system title bar sits.
- On Linux, with `"hidden"`, the host moves, resizes, maximizes and closes the window from the app's regions itself.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `hidden` | Supported | 0.2.0 | The default. The app draws the title bar. On macOS the traffic lights stay at its left. |
| `default` | Supported | 0.2.0 | The OS draws the title bar and its buttons. |
| `hiddenInset` | Partial | 0.2.0 | Treated as `"hidden"` on every OS, macOS included, with an advisory. |

## Examples

### Use the OS title bar

```ts
{
  "window": { "title": "Settings", "titleBarStyle": "default" }
}
```

## Related

- [window.titleBarHeight](config-window-title-bar-height.md)
- [app-region](app-region.md)
- [--window-control](window-control.md)
- [@media (display-mode)](display-mode.md)
- [appWindow.chrome](chrome.md)
