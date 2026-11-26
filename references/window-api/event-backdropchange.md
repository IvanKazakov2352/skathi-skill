# backdropchange

> Fires on `appWindow` when the window material, asked for or drawn, changes.

Source: https://skathi.land/window-api/event-backdropchange/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.addEventListener("backdropchange", (event: Event) => void)
```

## Behavior

- A plain `Event` with no payload; read the new state from `appWindow`, whose getters are already current in the handler.
- It fires when `backdrop` or `effectiveBackdrop` changes, as when macOS enters fullscreen.

## Examples

### Switch to an opaque theme when no material is drawn

```ts
import { appWindow } from "skathi:app";

const sync = () =>
  document.documentElement.classList.toggle("opaque", appWindow.effectiveBackdrop === "none");
appWindow.addEventListener("backdropchange", sync);
sync();
```

## Related

- [appWindow.backdrop](backdrop.md)
- [appWindow.effectiveBackdrop](effective-backdrop.md)
