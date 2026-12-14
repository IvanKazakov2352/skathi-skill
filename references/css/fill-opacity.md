# fill-opacity

> Sets the opacity of an SVG shape's fill.

Source: https://skathi.land/css/fill-opacity/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/fill-opacity

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0.5` | Supported | 0.2.0 |  |

## Examples

### Shade the area under a chart line

```css
.chart .area {
  fill: #7aa2ff;
  fill-opacity: 0.2;
}
.chart .line {
  fill: none;
  stroke: #7aa2ff;
}
```

## Limitations

- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead.

## Related

- [fill](fill.md)
