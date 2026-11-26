# anchor()

> Returns a position on an anchor element's edges, for the inset properties of a positioned element.

Source: https://skathi.land/css/function-anchor/

- Kind: Function (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/anchor

## Examples

### Instead: place a tooltip under its button from script

Call it again from a `ResizeObserver` or a `scroll` listener when the button can move.

```ts
function placeTooltip(button: HTMLElement, tooltip: HTMLElement) {
  const box = button.getBoundingClientRect();
  tooltip.style.position = "fixed";
  tooltip.style.left = box.left + box.width / 2 + "px";
  tooltip.style.top = box.bottom + 8 + "px";
  tooltip.style.transform = "translateX(-50%)";
}
```

## Instead

Position from script with `getBoundingClientRect()`.

## Related

- [anchor-name](anchor-name.md)
- [position-anchor](position-anchor.md)
- [anchor-size()](function-anchor-size.md)
