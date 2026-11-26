# navigator.windowControlsOverlay.visible

> Reports whether the app currently owns the title bar strip.

Source: https://skathi.land/window-api/visible/

- Kind: Property (Title bar and chrome)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/WindowControlsOverlay/visible

## Syntax

```ts
readonly navigator.windowControlsOverlay.visible: boolean
```

## Behavior

- It is `true` when `titleBarStyle` is `"hidden"`, the window is neither fullscreen nor minimized, and the host's temporary strip is gone.
- It does not depend on the `titleBarOverlay` buttons.
- It is not reactive; read `appWindow.chrome.overlayVisible` in templates.

## Examples

### Show the app's title bar only while it owns the strip

```ts
const overlay = navigator.windowControlsOverlay;

export function syncTitlebar(bar: HTMLElement) {
  const sync = () => (bar.hidden = !overlay.visible);
  overlay.addEventListener("geometrychange", sync);
  sync();
}
```

## Related

- [navigator.windowControlsOverlay](window-controls-overlay.md)
- [appWindow.chrome](chrome.md)
- [@media (display-mode)](display-mode.md)
