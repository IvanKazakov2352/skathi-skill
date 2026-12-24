# position-area

> Places a positioned element in a cell or a span of cells around its default anchor.

Source: https://skathi.land/css/position-area/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/position-area

## Behavior

- The cells are the containing block of the box: `max-height: 100%` is the height of the area, and the insets, `auto` margins and self-alignment work inside it.
- The box sits at the edge nearest the anchor, and centers on it across the other axis. `align-self` and `justify-self` change that.
- A box too large for its area slides towards the inside of the containing block. `safe` and `unsafe` in the self-alignment change that.
- Logical keywords are mapped left-to-right, top-to-bottom.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `bottom span-right` | Supported | 0.15.0 |  |
| `block-end` | Supported | 0.15.0 |  |
| `center` | Supported | 0.15.0 |  |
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

### Pin a badge to a corner of its avatar

A `::before` or `::after` is anchored to its element without a name.

```css
.avatar::after {
  content: "3";
  position: absolute;
  position-area: top right;
  margin: 0 0 -8px -8px;
}
```

## Related

- [position-anchor](position-anchor.md)
- [anchor-name](anchor-name.md)
- [position-try-fallbacks](position-try-fallbacks.md)
- [align-self](align-self.md)
- [justify-self](justify-self.md)
