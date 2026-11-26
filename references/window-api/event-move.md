# move

> Fires on `appWindow` when the main window's position on the screen changes.

Source: https://skathi.land/window-api/event-move/

- Kind: Event (Window events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.addEventListener("move", (event: Event) => void)
```

## Behavior

- A plain `Event` with no payload; read the new state from `appWindow`, whose getters are already current in the handler.
- While the user drags the window, it fires once a frame, not once per pixel.

## Examples

### Save the window position after the user moves it

```ts
import { appWindow } from "skathi:app";

let timer = 0;
appWindow.addEventListener("move", () => {
  clearTimeout(timer);
  timer = setTimeout(() => {
    localStorage.setItem("window-bounds", JSON.stringify(appWindow.getBounds()));
  }, 500);
});
```

## Edge cases

- On Windows, minimizing moves the window far off-screen, which may fire it.

## Limitations

- On macOS, the position is relative to the current screen, so a move to another screen can report a jump.
- On Linux under Wayland, it is not verified.

## Related

- [window.screenX / screenY](screen-x.md)
- [appWindow.getBounds()](get-bounds.md)
