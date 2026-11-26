# env(titlebar-area-*)

> CSS variables that give the position and size of the title bar area the app draws in.

Source: https://skathi.land/window-api/env-titlebar-area/

- Kind: Function (Title bar and chrome)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/env

## Syntax

```ts
env(titlebar-area-x | titlebar-area-y | titlebar-area-width | titlebar-area-height, <fallback>)
```

## Behavior

- In the main window, they match `getTitlebarAreaRect()` and are defined only while the overlay is visible. Otherwise the fallback applies, or the declaration is dropped without one.
- In a pop-out with `chrome="hidden"`, the area is always the pop-out's full width by its `titleBarHeight`, also in fullscreen.
- `safe-area-inset-*` are always `0px`.
- See [env()](../css/function-env.md) in the CSS reference.

## Examples

### Fit a custom title bar to the free area

The fallbacks apply in fullscreen and with the OS title bar.

```css
.titlebar {
  display: flex;
  align-items: center;
  height: env(titlebar-area-height, 36px);
  width: env(titlebar-area-width, 100%);
  app-region: drag;
}
```

## Edge cases

- `titlebar-area-y` is always `0px`. In the main window, `titlebar-area-x` is `0px` on Windows and Linux, and starts past the traffic lights on macOS. The default 78 px inset follows a custom button position.

## Related

- [navigator.windowControlsOverlay.getTitlebarAreaRect()](get-titlebar-area-rect.md)
- [window.titleBarHeight](config-window-title-bar-height.md)
- [<SkWindow titleBarHeight>](sk-window-title-bar-height.md)
- [@media (display-mode)](display-mode.md)
