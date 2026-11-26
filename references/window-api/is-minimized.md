# appWindow.isMinimized()

> Returns whether the main window is minimized.

Source: https://skathi.land/window-api/is-minimized/

- Kind: Method (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.isMinimized(): boolean
```

Returns: `true` while the window is minimized.

## Behavior

- It is reactive and re-reads the window first.

## Examples

### Count unread messages while minimized

```ts
import { appWindow } from "skathi:app";

let unread = 0;

export function onMessage() {
  if (!appWindow.isMinimized()) return;
  unread += 1;
  void navigator.setAppBadge(unread);
}

appWindow.addEventListener("restore", () => {
  unread = 0;
  void navigator.clearAppBadge();
});
```

## Limitations

- On Linux under Wayland, it always returns `false`.

## Related

- [appWindow.minimize()](minimize.md)
- [appWindow.restore()](restore.md)
- [minimize](event-minimize.md)
- [document.visibilityState / hidden](document-visibility-state.md)
