# stroke-width

> Sets the width of an SVG shape's outline.

Source: https://skathi.land/css/stroke-width/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/stroke-width

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.2.0 |  |
| `2` | Supported | 0.2.0 |  |

## Examples

### Thicken the active line of a chart

```css
.chart path {
  fill: none;
  stroke: currentColor;
  stroke-width: 1.5;
}
.chart path.active {
  stroke-width: 3;
}
```

## Edge cases

- `stroke-width` does not animate: a transition on it jumps to the end value.

## Limitations

- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead.

## Related

- [stroke](stroke.md)
