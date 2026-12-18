# moveend / resizeend

> Fires on `appWindow` when the system's move or resize of the main window ends: the user let go of the title bar, an edge or a `startDragging()` grip.

Source: https://skathi.land/window-api/event-moveend/

- Kind: Event (Window events)
- Status in Skathi: Partial since 0.11.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.addEventListener("moveend" | "resizeend", (event: Event) => void)
```

## Behavior

- A plain `Event` with no payload; read the new state from `appWindow`, whose getters are already current in the handler.
- After `startDragging()` the system runs its own move and the page gets no `pointerup`: this is the event that says the button is up. It fires once per drag, after the last `move` or `resize`, also when the window did not end up moving.
- Windows: every move and resize loop of the window, from the title bar, an edge, `app-region: drag`, `startDragging()` or `startResizeDragging()`, as `WM_EXITSIZEMOVE`. It ends what the loop started (see `movestart`): a resize, a move, or both. A loop that did neither ends as a `moveend`.
- On macOS, `moveend` follows a drag started by `startDragging()` or an `app-region: drag` area. Releasing a resize grip or the window's edge fires `resizeend`.
- Linux: after `startDragging()`, `startResizeDragging()`, `app-region: drag` or a resize edge, at the first pointer movement over the window without a button held, which is when the compositor hands the pointer back.

## Examples

### Snap a mini player to the nearest corner once the user lets go

```ts
import { appWindow } from "skathi:app";

appWindow.addEventListener("moveend", () => {
  const b = appWindow.getBounds();
  const left = b.x - screen.availLeft < screen.availLeft + screen.availWidth - (b.x + b.width);
  const top = b.y - screen.availTop < screen.availTop + screen.availHeight - (b.y + b.height);
  appWindow.setBounds({
    x: left ? screen.availLeft + 16 : screen.availLeft + screen.availWidth - b.width - 16,
    y: top ? screen.availTop + 16 : screen.availTop + screen.availHeight - b.height - 16,
  });
});
```

## Limitations

- macOS: a drag of the system title bar (`titleBarStyle: "default"`) fires no `moveend`: AppKit moves the window without telling the app when the drag ends.
- Linux: if the pointer leaves the window as the drag ends (the window stopped at a screen edge), it fires when the pointer next moves over the window.

## Related

- [movestart / resizestart](event-movestart.md)
- [move](event-move.md)
- [appWindow.startDragging()](start-dragging.md)
- [appWindow.startResizeDragging()](start-resize-dragging.md)
