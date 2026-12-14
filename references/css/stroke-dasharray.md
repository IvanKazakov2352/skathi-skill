# stroke-dasharray

> Sets the pattern of dashes and gaps of an SVG outline.

Source: https://skathi.land/css/stroke-dasharray/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/stroke-dasharray

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `4 2` | Supported | 0.2.0 |  |

## Examples

### Draw a dashed selection rectangle

```css
.selection-rect {
  fill: #7aa2ff14;
  stroke: #7aa2ff;
  stroke-width: 1;
  stroke-dasharray: 4 3;
}
```

## Edge cases

- `stroke-dasharray: none` removes the dashes.

## Limitations

- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead.

## Related

- [stroke](stroke.md)
