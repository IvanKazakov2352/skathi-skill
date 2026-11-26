# @media (display-mode)

> Tests how the app is displayed: in a browser tab, standalone, fullscreen, and so on.

Source: https://skathi.land/css/media-display-mode/

- Kind: Media feature (Media features)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/display-mode

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `standalone` | Supported | 0.2.0 |  |
| `window-controls-overlay` | Supported | 0.2.0 |  |
| `fullscreen` | Supported | 0.2.0 |  |
| `browser` | Supported | 0.2.0 | Never matches. |

## Examples

### Hide a custom titlebar in fullscreen

```css
.titlebar {
  height: 36px;
  app-region: drag;
}

@media (display-mode: fullscreen) {
  .titlebar {
    display: none;
  }
}
```

### Draw your own titlebar only when the OS does not

With `titleBarStyle: "default"` in the `window` section of `sk.config.json`, the OS draws the title bar and the window reports `standalone` instead.

```css
.titlebar {
  display: none;
}

@media (display-mode: window-controls-overlay) {
  .titlebar {
    display: flex;
  }
}
```

## Edge cases

- A window with the default `titleBarStyle: "hidden"` matches `window-controls-overlay`; one with `titleBarStyle: "default"` matches `standalone`.
- `fullscreen` replaces either mode while the window is fullscreen.
- A popout with OS chrome matches `standalone`; one without matches `window-controls-overlay`.
- `minimal-ui` and `picture-in-picture` never match, like `browser`. An unknown value drops the whole block with an advisory.
