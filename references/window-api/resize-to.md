# window.resizeTo()

> Resizes the main window to the given outer size, frame included.

Source: https://skathi.land/window-api/resize-to/

- Kind: Function (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/resizeTo

## Syntax

```ts
window.resizeTo(width: number, height: number): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `width` | `number` | Outer width in CSS px. |
| `height` | `number` | Outer height in CSS px. |

Returns: `undefined`.

## Behavior

- It is `appWindow.setBounds({ width, height })`: the size is the one `getBounds()` reports, as in a browser.
- The size is clamped to the work area.
- To size the client area instead, call `appWindow.setContentBounds({ width, height })`.

## Examples

### Grow the window when a details panel opens

```ts
export function openDetails(panel: HTMLElement) {
  panel.hidden = false;
  if (outerWidth < 960) resizeTo(960, outerHeight);
}
```

## Related

- [appWindow.setBounds()](set-bounds.md)
- [appWindow.setContentBounds()](set-content-bounds.md)
- [window.resizeBy()](resize-by.md)
- [window.outerWidth / outerHeight](outer-width.md)
