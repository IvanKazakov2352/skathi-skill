# minimize

> Fires on `appWindow` when the main window is minimized.

Source: https://skathi.land/window-api/event-minimize/

- Kind: Event (Window events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.addEventListener("minimize", (event: Event) => void)
```

## Behavior

- A plain `Event` with no payload; read the new state from `appWindow`, whose getters are already current in the handler.
- It fires after `visibilitychange` in the same frame.

## Examples

### Pause playback when the window is minimized

```ts
import { appWindow } from "skathi:app";

export function pauseWhenMinimized(player: HTMLMediaElement) {
  appWindow.addEventListener("minimize", () => player.pause());
}
```

## Limitations

- On Linux under Wayland, it never fires. Listen to `blur` there.

## Related

- [restore](event-restore.md)
- [appWindow.minimize()](minimize.md)
- [appWindow.isMinimized()](is-minimized.md)
- [visibilitychange](event-visibilitychange.md)
