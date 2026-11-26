# document.title

> Reads or sets the main window's title.

Source: https://skathi.land/window-api/document-title/

- Kind: Property (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Document/title

## Syntax

```ts
document.title: string
```

## Behavior

- The same value as `appWindow.title`. Whitespace is collapsed on read, and the OS receives the text as written.
- It is not reactive; read `appWindow.title` in templates.

## Examples

### Show the unread count in the title

```ts
export function showUnread(count: number) {
  document.title = count > 0 ? "(" + count + ") Mail" : "Mail";
}
```

## Related

- [appWindow.title](title.md)
- [window.title](config-window-title.md)
