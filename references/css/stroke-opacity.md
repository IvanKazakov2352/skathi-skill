# stroke-opacity

> Sets the opacity of an SVG shape's outline.

Source: https://skathi.land/css/stroke-opacity/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/stroke-opacity

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0.5` | Supported | 0.2.0 |  |

## Examples

### Draw faint grid lines

```css
.chart-grid line {
  stroke: currentColor;
  stroke-opacity: 0.12;
  stroke-width: 1;
}
```

## Limitations

- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead.

## Related

- [stroke](stroke.md)
