# fullscreenchange (appWindow)

> Fires on `appWindow` when the main window enters or leaves fullscreen, by any route.

Source: https://skathi.land/window-api/event-fullscreenchange/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.addEventListener("fullscreenchange", (event: Event) => void)
```

## Behavior

- A plain `Event` with no payload; read the new state from `appWindow`, whose getters are already current in the handler.
- It covers `setFullscreen()`, element fullscreen and the macOS green button. On macOS, AppKit’s did-enter or did-exit notification marks completion.
- It fires after `resize`, as the Fullscreen spec orders them.

## Examples

### Mark the page while the window is fullscreen

```ts
import { appWindow } from "skathi:app";

appWindow.addEventListener("fullscreenchange", () => {
  document.body.classList.toggle("fullscreen", appWindow.isFullscreen());
});
```

## Related

- [appWindow.isFullscreen()](is-fullscreen.md)
- [appWindow.setFullscreen()](set-fullscreen.md)
- [fullscreenchange (element)](event-document-fullscreenchange.md)
