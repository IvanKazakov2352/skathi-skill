# focus

> Fires on `window` and on `appWindow` when the main window becomes the active window.

Source: https://skathi.land/window-api/event-focus/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/focus_event

## Syntax

```ts
addEventListener("focus", (event: Event) => void)
appWindow.addEventListener("focus", (event: Event) => void)
```

## Behavior

- It fires on `window` first, then on `appWindow`.
- A pop-out's activation is `<SkWindow @focus>`.

## Examples

### Refresh the inbox when the user comes back

```ts
export function refreshOnReturn(refresh: () => void) {
  addEventListener("focus", refresh);
}
```

## Related

- [blur](event-blur.md)
- [appWindow.isFocused()](is-focused.md)
- [document.hasFocus()](document-has-focus.md)
- [<SkWindow @focus>](sk-window-event-focus.md)
