# restore

> Fires on `appWindow` when the main window comes back from minimized.

Source: https://skathi.land/window-api/event-restore/

- Kind: Event (Window events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.addEventListener("restore", (event: Event) => void)
```

## Behavior

- A plain `Event` with no payload; read the new state from `appWindow`, whose getters are already current in the handler.
- It means only that the window left the minimized state; leaving maximized is `unmaximize`.

## Examples

### Clear the badge when the user restores the window

```ts
import { appWindow } from "skathi:app";

appWindow.addEventListener("restore", () => {
  void navigator.clearAppBadge();
});
```

## Limitations

- On Linux under Wayland, it never fires. Listen to `focus` there.

## Related

- [minimize](event-minimize.md)
- [appWindow.restore()](restore.md)
- [appWindow.isMinimized()](is-minimized.md)
