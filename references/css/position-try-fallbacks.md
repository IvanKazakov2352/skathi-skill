# position-try-fallbacks

> Lists other positions for a positioned element that does not fit in its own.

Source: https://skathi.land/css/position-try-fallbacks/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/position-try-fallbacks

## Behavior

- The box takes the first position in which its margin box fits, and keeps it until it no longer fits. Scrolling back and forth around an edge does not make it jump.
- When it fits nowhere, it stays in the position it has and slides inside its containing block.
- The position is chosen in the frame that draws it. `getComputedStyle()` gives the insets and `position-area` in use.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `flip-block, flip-inline, flip-start` | Supported | 0.15.0 | Mirrors the box over its anchor, or over the diagonal. |
| `flip-x, flip-y` | Supported | 0.15.0 | The same as `flip-inline` and `flip-block`. |
| `a dashed name` | Supported | 0.15.0 | The position a `@position-try` rule describes, alone or with flips. |
| `a position area` | Supported | 0.15.0 | The box in another `position-area`. |
| `flip-block, flip-inline` | Supported | 0.15.0 |  |
| `--a flip-start` | Supported | 0.15.0 |  |
| `top span-left` | Supported | 0.15.0 |  |
| `none` | Supported | 0.15.0 |  |

## Examples

### Open a menu under its button

[Menus and tooltips with CSS anchors](../guides/anchor-positioning.md) builds on this one.

```css
.trigger {
  anchor-name: --trigger;
}
.menu {
  position: fixed;
  position-anchor: --trigger;
  position-area: bottom span-right;
  position-try-fallbacks: flip-block, flip-inline, flip-block flip-inline;
  min-width: anchor-size(width);
}
```

## Related

- [@position-try](at-position-try.md)
- [position-try-order](position-try-order.md)
- [position-try](position-try.md)
- [position-area](position-area.md)
- [position-visibility](position-visibility.md)
