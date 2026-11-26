# visibilitychange

> Fires on `document` when the main window becomes hidden or visible.

Source: https://skathi.land/window-api/event-visibilitychange/

- Kind: Event (Window events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: partial since 0.3.0, Linux: partial since 0.3.0
- MDN: https://developer.mozilla.org/docs/Web/API/Document/visibilitychange_event

## Syntax

```ts
document.addEventListener("visibilitychange", (event: Event) => void)
```

## Behavior

- Hidden means hidden with `hide()` or minimized, and on Windows also on another virtual desktop or fully covered (also while focused), and while the system has turned the display off.
- It fires before `minimize` and `restore` in the same frame.

## Examples

### Stop polling while the window cannot be seen

```ts
let timer = 0;

export function poll(fetchStatus: () => void) {
  const sync = () => {
    clearInterval(timer);
    if (document.visibilityState === "visible") timer = setInterval(fetchStatus, 5000);
  };
  document.addEventListener("visibilitychange", sync);
  sync();
}
```

## Limitations

- On macOS and Linux, covering the window or moving it to another desktop does not fire it.
- On Linux under Wayland, it never fires.

## Related

- [document.visibilityState / hidden](document-visibility-state.md)
- [minimize](event-minimize.md)
- [appWindow.hide()](hide.md)
