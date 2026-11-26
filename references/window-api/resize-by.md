# window.resizeBy()

> Grows or shrinks the main window by the given amounts.

Source: https://skathi.land/window-api/resize-by/

- Kind: Function (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/resizeBy

## Syntax

```ts
window.resizeBy(dx: number, dy: number): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `dx` | `number` | Change in width, in CSS px. |
| `dy` | `number` | Change in height, in CSS px. |

Returns: `undefined`.

## Behavior

- It adds `dx` and `dy` to the outer size, as `resizeTo()` sets it. The size is clamped to the work area.

## Examples

### Widen the window by a sidebar's width

```ts
export function showSidebar(sidebar: HTMLElement) {
  sidebar.hidden = false;
  resizeBy(sidebar.offsetWidth, 0);
}
```

## Related

- [window.resizeTo()](resize-to.md)
- [appWindow.setBounds()](set-bounds.md)
