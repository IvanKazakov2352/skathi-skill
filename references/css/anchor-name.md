# anchor-name

> Names an element as an anchor that other positioned elements can be placed against.

Source: https://skathi.land/css/anchor-name/

- Kind: Property (Layout)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/anchor-name

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `--a` | Unsupported |  | Not applied by the app stylesheet mapper. |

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

## Edge cases

- A declaration prints an advisory in `sk dev` and changes nothing, and `CSS.supports()` answers `false` for it.

## Instead

Position from script with `getBoundingClientRect()`.

## Related

- [position-anchor](position-anchor.md)
- [anchor()](function-anchor.md)
