# beforeunload

> Fires on `window` before the app closes; cancelling it can block the close, but no dialog is shown.

Source: https://skathi.land/window-api/event-beforeunload/

- Kind: Event (Window events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Window/beforeunload_event

## Syntax

```ts
addEventListener("beforeunload", (event: Event) => void)
```

## Behavior

- It fires only when `close-requested` was not cancelled.
- `preventDefault()` blocks the close only after the user has pressed a key or a mouse button in the app, as in Chrome.
- If it blocks the close and nothing listens to `close-requested`, an advisory explains that the close button now does nothing.
- It does not fire for `appWindow.close()` or `window.close()`.

## Examples

### Flush a draft as the app closes

`pagehide` covers more close paths; prefer it for saving.

```ts
export function keepDraft(editor: HTMLTextAreaElement) {
  addEventListener("beforeunload", () => {
    localStorage.setItem("draft", editor.value);
  });
}
```

## Edge cases

- No confirmation prompt exists, and `returnValue` has no effect.

## Instead

To ask the user, cancel `close-requested` on `appWindow`, show the app's own dialog, and call `appWindow.close()` when they confirm.

## Related

- [close-requested](event-close-requested.md)
- [pagehide](event-pagehide.md)
- [appWindow.close()](close.md)
