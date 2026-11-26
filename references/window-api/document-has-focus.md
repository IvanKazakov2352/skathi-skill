# document.hasFocus()

> Returns whether the main window is the active window.

Source: https://skathi.land/window-api/document-has-focus/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Document/hasFocus

## Syntax

```ts
document.hasFocus(): boolean
```

Returns: `true` while the main window is active.

## Behavior

- It reads the state of the last frame. It is not reactive; use `appWindow.isFocused()` in templates.

## Examples

### Mark a message read only once the user is looking

```ts
export function whenSeen(markRead: () => void) {
  if (document.hasFocus()) markRead();
  else addEventListener("focus", markRead, { once: true });
}
```

## Related

- [appWindow.isFocused()](is-focused.md)
- [focus](event-focus.md)
- [blur](event-blur.md)
