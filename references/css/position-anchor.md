# position-anchor

> Sets the default anchor element of a positioned element.

Source: https://skathi.land/css/position-anchor/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/position-anchor

## Behavior

- The box follows its default anchor through scrolling, in the same frame. An anchor it only names in `anchor()` moves it when the layout changes, not when a scroll container between them scrolls.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.15.0 | The implicit anchor when `position-area` is set, or none. |
| `auto` | Supported | 0.15.0 | The implicit anchor: for `::before` and `::after`, the element they belong to. |
| `match-parent` | Supported | 0.15.0 | The default anchor of the parent. |
| `--a` | Supported | 0.15.0 |  |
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

- [anchor-name](anchor-name.md)
- [position-area](position-area.md)
- [position-visibility](position-visibility.md)
- [anchor()](function-anchor.md)
