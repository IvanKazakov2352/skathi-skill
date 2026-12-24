# anchor()

> Returns a position on an anchor element's edges, for the inset properties of a positioned element.

Source: https://skathi.land/css/function-anchor/

- Kind: Function (Layout)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/anchor

## Behavior

- `anchor(--name bottom)` reads a named anchor, `anchor(bottom)` the one in `position-anchor`.
- The second argument is used when there is no such anchor. Without it the property is `auto`, and a margin is 0.
- Works in `calc()` and the other math functions.
- Transitions of an inset that reads an anchor run when the anchor or its position changes.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `top, right, bottom, left` | Supported | 0.15.0 |  |
| `inside, outside` | Supported | 0.15.0 | The anchor's edge on the property's own side, or across from it. |
| `start, end, self-start, self-end, center` | Supported | 0.15.0 |  |
| `percentages` | Supported | 0.15.0 | From the anchor's start edge to its end edge. |

## Examples

### Slide an underline to the selected tab

```css
.tab[aria-selected="true"] {
  anchor-name: --selected;
}
.underline {
  position: absolute;
  top: anchor(--selected bottom);
  left: anchor(--selected left);
  width: anchor-size(--selected width);
  height: 2px;
  transition:
    left 160ms ease,
    width 160ms ease;
}
```

## Edge cases

- A side in the other axis, such as `top: anchor(left)`, is treated as having no anchor: the fallback applies.
- `getComputedStyle()` returns the used length in px.

## Limitations

- Not applied in `@keyframes` and `element.animate()`.

## Related

- [anchor-name](anchor-name.md)
- [position-anchor](position-anchor.md)
- [position-area](position-area.md)
- [anchor-size()](function-anchor-size.md)
