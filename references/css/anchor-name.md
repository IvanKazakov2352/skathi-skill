# anchor-name

> Names an element as an anchor that other positioned elements can be placed against.

Source: https://skathi.land/css/anchor-name/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/anchor-name

## Behavior

- When several elements have the name, a box takes its nearest ancestor with it, or else the last one in the document.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `--a` | Supported | 0.15.0 |  |
| `--a, --b` | Supported | 0.15.0 |  |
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

## Edge cases

- An element with `display: none` is no anchor. A box that looks for it is placed by its other properties.
- An `absolute` or `fixed` anchor must come before the box in the document, and a box's own containing block is never its anchor.

## Limitations

- A `::before` or `::after` cannot be an anchor.

## Related

- [position-anchor](position-anchor.md)
- [anchor-scope](anchor-scope.md)
- [position-area](position-area.md)
- [anchor()](function-anchor.md)
