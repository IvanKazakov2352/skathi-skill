# window.blur()

> Would send the main window to the back; it does nothing, as in every current browser.

Source: https://skathi.land/window-api/window-blur/

- Kind: Function (Main window)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/Window/blur

## Syntax

```ts
window.blur(): void
```

Returns: `undefined`.

## Instead

Minimize the window with `appWindow.minimize()`, or hide it with `appWindow.hide()`.

## Related

- [window.focus()](window-focus.md)
- [appWindow.minimize()](minimize.md)
