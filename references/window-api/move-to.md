# window.moveTo()

> Moves the main window's top-left corner to a screen position.

Source: https://skathi.land/window-api/move-to/

- Kind: Function (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- MDN: https://developer.mozilla.org/docs/Web/API/Window/moveTo

## Syntax

```ts
window.moveTo(x: number, y: number): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `number` | Left edge of the outer window, in CSS px. |
| `y` | `number` | Top edge of the outer window, in CSS px. |

Returns: `undefined`.

## Behavior

- It is `appWindow.setBounds({ x, y })`.
- On Windows, the position is clamped into the work area of the monitor it lands on, so the window can move to another monitor.

## Examples

### Snap the window to the top-left of the work area

```ts
export function snapTopLeft() {
  moveTo(screen.availLeft, screen.availTop);
}
```

## Limitations

- On Linux under Wayland, it does nothing and prints an advisory: the compositor places the window.

## Related

- [appWindow.setBounds()](set-bounds.md)
- [window.moveBy()](move-by.md)
- [window.screen](screen.md)
