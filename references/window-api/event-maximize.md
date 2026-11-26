# maximize

> Fires on `appWindow` when the main window becomes maximized.

Source: https://skathi.land/window-api/event-maximize/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.addEventListener("maximize", (event: Event) => void)
```

## Behavior

- A plain `Event` with no payload; read the new state from `appWindow`, whose getters are already current in the handler.
- A `geometrychange` follows in the same frame.
- On macOS, it fires when the window is zoomed.

## Examples

### Drop the window's rounded corners while maximized

```ts
import { appWindow } from "skathi:app";

const sync = () => document.documentElement.classList.toggle("maximized", appWindow.isMaximized());
appWindow.addEventListener("maximize", sync);
appWindow.addEventListener("unmaximize", sync);
sync();
```

## Related

- [unmaximize](event-unmaximize.md)
- [appWindow.isMaximized()](is-maximized.md)
- [appWindow.maximize()](maximize.md)
