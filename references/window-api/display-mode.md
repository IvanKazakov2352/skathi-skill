# @media (display-mode)

> Matches how the window is shown: with the app's own title bar, with the OS title bar, or fullscreen.

Source: https://skathi.land/window-api/display-mode/

- Kind: Property (Title bar and chrome)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/@media/display-mode

## Syntax

```ts
@media (display-mode: window-controls-overlay | standalone | fullscreen) { … }
```

## Behavior

- Each window answers for itself: CSS in a pop-out is evaluated against the pop-out.
- `appWindow.chrome.displayMode` reads the main window's value from JS.
- See [display-mode](../css/media-display-mode.md) in the CSS reference.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `window-controls-overlay` | Supported | 0.2.0 | The window or pop-out has `titleBarStyle` or `chrome` `"hidden"`. |
| `standalone` | Supported | 0.2.0 | The OS draws the title bar. |
| `fullscreen` | Supported | 0.2.0 | The main window is fullscreen. |
| `browser` | Supported | 0.2.0 | Never matches. |
| `minimal-ui` | Supported | 0.2.0 | Never matches. |
| `picture-in-picture` | Supported | 0.2.0 | Never matches. |

## Examples

### Hide the custom title bar in fullscreen

```css
.titlebar {
  height: env(titlebar-area-height, 36px);
  app-region: drag;
}

@media (display-mode: fullscreen) {
  .titlebar {
    display: none;
  }
}
```

## Edge cases

- A fullscreen pop-out keeps matching its `chrome` mode, not `fullscreen`.

## Related

- [appWindow.chrome](chrome.md)
- [window.titleBarStyle](config-window-title-bar-style.md)
- [<SkWindow chrome>](sk-window-chrome.md)
- [env(titlebar-area-*)](env-titlebar-area.md)
