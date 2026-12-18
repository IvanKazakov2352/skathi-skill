# movestart / resizestart

> Fires on `appWindow` when the system's move or resize of the main window begins, before the first frame at a new size.

Source: https://skathi.land/window-api/event-movestart/

- Kind: Event (Window events)
- Status in Skathi: Partial since 0.13.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- New in 0.13: Arrived in 0.13.0.
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.addEventListener("movestart" | "resizestart", (event: Event) => void)
```

## Behavior

- A plain `Event` with no payload; read the new state from `appWindow`, whose getters are already current in the handler.
- Each `movestart` is followed by exactly one `moveend`, and each `resizestart` by one `resizeend`. `resize` reports a size that has already changed, and cannot tell a drag from `setBounds()`. Starts fire before `resize` on both `window` and `appWindow`.
- Windows: at the press when it already says what it is (a sizing border, `startResizeDragging()`, `startDragging()`, an `app-region: drag` press), otherwise at the loop's first step. A loop that both moves and resizes (Alt+Space, then the arrow keys) fires both starts and both ends.
- On macOS, dragging an edge or calling `startResizeDragging()` fires `resizestart`. A drag from `startDragging()` or an `app-region: drag` area fires `movestart`.
- Linux: when `startDragging()`, `startResizeDragging()`, `app-region: drag` or a resize edge hands the pointer to the compositor.

## Examples

### Hide the overlay controls while the user resizes

```ts
import { appWindow } from "skathi:app";

const bar = document.querySelector<HTMLElement>(".controls")!;
appWindow.addEventListener("resizestart", () => (bar.hidden = true));
appWindow.addEventListener("resizeend", () => (bar.hidden = false));
```

## Limitations

- macOS: a drag of the system title bar (`titleBarStyle: "default"`) fires neither event. A drag the app starts arrives together with its `moveend`, since AppKit runs it to the end before the next frame.
- Windows: a window drag a finger drives (`startDragging()` from a touch) fires neither event, nor `moveend`.

## Related

- [moveend / resizeend](event-moveend.md)
- [resize](event-resize.md)
- [appWindow.startDragging()](start-dragging.md)
- [appWindow.startResizeDragging()](start-resize-dragging.md)
