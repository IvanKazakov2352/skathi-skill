# window.moveBy()

> Moves the main window by the given offsets.

Source: https://skathi.land/window-api/move-by/

- Kind: Function (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- MDN: https://developer.mozilla.org/docs/Web/API/Window/moveBy

## Syntax

```ts
window.moveBy(dx: number, dy: number): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `dx` | `number` | Horizontal offset in CSS px. |
| `dy` | `number` | Vertical offset in CSS px. |

Returns: `undefined`.

## Behavior

- It is `appWindow.setBounds({ x: screenX + dx, y: screenY + dy })`.

## Examples

### Nudge the window with Ctrl and the arrow keys

```ts
const steps: Record<string, [number, number]> = {
  ArrowLeft: [-10, 0],
  ArrowRight: [10, 0],
  ArrowUp: [0, -10],
  ArrowDown: [0, 10],
};

addEventListener("keydown", (e) => {
  const step = e.ctrlKey ? steps[e.key] : undefined;
  if (step) moveBy(step[0], step[1]);
});
```

## Limitations

- On Linux under Wayland, it does nothing and prints an advisory: the compositor places the window.

## Related

- [window.moveTo()](move-to.md)
- [appWindow.setBounds()](set-bounds.md)
- [window.screenX / screenY](screen-x.md)
