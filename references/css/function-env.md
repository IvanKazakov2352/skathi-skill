# env()

> Inserts a value defined by the user agent, such as safe-area insets.

Source: https://skathi.land/css/function-env/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/env

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `safe-area-inset-*` | Supported | 0.2.0 |  |
| `titlebar-area-*` | Supported | 0.2.0 | Window Controls Overlay. |

## Examples

### Fit a custom titlebar to the window controls

The fallbacks apply when the window has no overlay, as in fullscreen.

```css
.titlebar {
  display: flex;
  align-items: center;
  height: env(titlebar-area-height, 36px);
  width: env(titlebar-area-width, 100%);
  padding-left: env(titlebar-area-x, 0px);
  app-region: drag;
}
```

## Edge cases

- The `titlebar-area-*` variables exist only while the content owns the titlebar strip: not with `titleBarStyle: "default"`, in fullscreen or while minimized. Then the fallback applies, or the declaration is silently invalid without one.
- `titlebar-area-y` is `0px`. `titlebar-area-x` is `0px`, except in the main window on macOS, where the area starts past the traffic lights at `78px`. In a popout without OS chrome, the area spans the popout's full width.
- `safe-area-inset-*` are always `0px`.
- Names are case-sensitive. An unknown name without a fallback makes the declaration invalid, with an advisory.
