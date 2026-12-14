# border-image

> Draws an image or gradient in place of an element's border.

Source: https://skathi.land/css/border-image/

- Kind: Shorthand (Backgrounds and borders)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/border-image

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `url(a.png) 10` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Examples

### Instead: Draw a gradient border

The ring is an empty overlay, so the card's text stays uncovered.

```css
.price-card {
  position: relative;
  border-radius: 12px;
}
.price-card .ring {
  position: absolute;
  inset: 0;
  padding: 2px;
  border-radius: inherit;
  background: linear-gradient(135deg, #8b5cf6, #06b6d4);
  mask: linear-gradient(#fff 0 0) content-box, linear-gradient(#fff 0 0);
  mask-composite: exclude;
}
```

## Edge cases

- A declaration prints an advisory, and `CSS.supports("border-image", …)` returns `false`.

## Instead

For a gradient border, use `background` with `mask` (see Effects), or a wrapper with padding.

## Related

- [mask](mask.md)
- [border](border.md)
