# appWindow.pinchResize

> Lets a pinch resize the main window about its centre.

Source: https://skathi.land/window-api/pinch-resize/

- Kind: Property (Main window)
- Status in Skathi: Partial since 0.13.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.pinchResize: { keepAspect?: boolean } | null
```

## Behavior

- The default is `null`. Set `{}` to resize from the gesture’s starting frame and cumulative scale. The client keeps its starting aspect ratio and stops at size limits or the work area. With `keepAspect: false`, each axis can reach its limit independently. A ratio set with `setAspectRatio()` always applies.
- The [options agreed in #344](https://github.com/argon-chat/skathi/issues/344#issuecomment-7534180961) exclude `margin` and `passModifiers`. The window can reach the work area’s edges. To reserve Alt or Option plus pinch for page zoom, call `preventDefault()` on `gesturestart` when `event.altKey` is true.
- Cancelling `gesturestart` leaves the entire gesture to the page. A pinch that resizes the window still fires gesture events and skips the synthetic Ctrl+wheel. A Ctrl+mouse wheel always goes to the page.
- The window fires `resizestart`, `resize` as its size changes and `resizeend` when the pinch ends or is cancelled. A fixed-size, maximized or fullscreen window leaves pinches to the page.
- Skathi uses macOS trackpad magnification, Windows precision touchpad and two-finger touch gestures, and Linux pinch events where available. Wayland keeps control of the window’s position.

## Examples

### Reserve Alt or Option plus pinch for page zoom

```ts
import { appWindow } from "skathi:app";

appWindow.pinchResize = {};
addEventListener("gesturestart", event => {
  if (event.altKey) event.preventDefault();
});
```

## Related

- [appWindow.setAspectRatio()](set-aspect-ratio.md)
- [appWindow.setMinSize()](set-min-size.md)
- [appWindow.setMaxSize()](set-max-size.md)
- [movestart / resizestart](event-movestart.md)
- [moveend / resizeend](event-moveend.md)
