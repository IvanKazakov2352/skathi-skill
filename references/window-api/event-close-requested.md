# close-requested

> Fires on `appWindow` when the user asks to close the main window; cancel it to keep the window open.

Source: https://skathi.land/window-api/event-close-requested/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.addEventListener("close-requested", (event: Event) => void)
```

## Behavior

- It fires for the title bar's close button, a `--window-control: close` element and the `titleBarOverlay` close button, Alt+F4, the taskbar's Close, macOS's red button and a `WM_CLOSE` from another process.
- `event.preventDefault()` keeps the window open. It works also when the user has not interacted with the app yet, so an app can hide to the tray.
- When no listener cancels it, `beforeunload` fires, then `pagehide`, then the app quits.
- It does not fire for `appWindow.close()`, `window.close()`, a tray `role: "quit"` item, the session ending, or a pop-out's close.
- The veto is read synchronously, so decide in the handler and show any dialog afterwards.
- Like Tauri's `onCloseRequested` or Electron's `close` event.

## Examples

### Hide to the tray instead of closing

```ts
import { appTray, appWindow } from "skathi:app";

appWindow.addEventListener("close-requested", (e) => {
  if (!appTray.available) return;
  e.preventDefault();
  appWindow.hide();
});
```

### Confirm before discarding unsaved work

Show a dialog while `confirmClose` is `true`; its Discard button calls `discardAndClose`.

```ts
import { ref } from "vue";
import { appWindow } from "skathi:app";

export const dirty = ref(false);
export const confirmClose = ref(false);

appWindow.addEventListener("close-requested", (e) => {
  if (!dirty.value) return;
  e.preventDefault();
  confirmClose.value = true;
});

export const discardAndClose = () => appWindow.close();
```

## Edge cases

- A listener that throws counts as no veto, and the app closes.

## Related

- [appWindow.close()](close.md)
- [appWindow.hide()](hide.md)
- [beforeunload](event-beforeunload.md)
- [pagehide](event-pagehide.md)
- [appTray](app-tray.md)
