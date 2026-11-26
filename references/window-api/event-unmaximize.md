# unmaximize

> Fires on `appWindow` when the main window leaves the maximized state.

Source: https://skathi.land/window-api/event-unmaximize/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.addEventListener("unmaximize", (event: Event) => void)
```

## Behavior

- A plain `Event` with no payload; read the new state from `appWindow`, whose getters are already current in the handler.
- On macOS, it fires when the window leaves the zoomed state.

## Examples

### Save the restored size after un-maximizing

`getBounds()` can still read the maximized rectangle in this frame; save again on the next `move` or `resize` if exact values matter.

```ts
import { appWindow } from "skathi:app";

appWindow.addEventListener("unmaximize", () => {
  localStorage.setItem("window-bounds", JSON.stringify(appWindow.getBounds()));
});
```

## Related

- [maximize](event-maximize.md)
- [appWindow.unmaximize()](unmaximize.md)
- [appWindow.isMaximized()](is-maximized.md)
