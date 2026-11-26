# window.open()

> Opens an `http:`, `https:` or `mailto:` URL with the system handler; it never opens a second window of the app.

Source: https://skathi.land/window-api/window-open/

- Kind: Function (Pop-out windows)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/API/Window/open

## Syntax

```ts
window.open(url?: string, target?: string, features?: string): null
```

Returns: `null` in every case.

## Behavior

- An external URL goes to the system browser or mail client, as with `noopener`.
- Any other call (no URL, a relative URL, `about:blank`) does nothing. There is one document; a pop-out shares it.
- See [window.open](../web-platform/window-open.md) in the web platform reference.

## Instead

Mount a `<SkWindow>` to show part of the app in a second window.

## Related

- [<SkWindow>](sk-window.md)
