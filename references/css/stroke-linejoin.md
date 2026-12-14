# stroke-linejoin

> Sets the shape drawn where two segments of an SVG outline meet.

Source: https://skathi.land/css/stroke-linejoin/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/stroke-linejoin

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `round` | Supported | 0.2.0 |  |
| `bevel` | Supported | 0.2.0 |  |

## Examples

### Soften the corners of a line chart

```css
.line-chart polyline {
  fill: none;
  stroke: #7aa2ff;
  stroke-width: 2;
  stroke-linejoin: round;
}
```

## Limitations

- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead.

## Related

- [stroke](stroke.md)
