# shape-rendering

> Hints the trade-off between speed, crisp edges and geometric precision when rendering SVG shapes.

Source: https://skathi.land/css/shape-rendering/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/shape-rendering

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `crispEdges` | Supported | 0.2.0 |  |

## Examples

### Keep 1px grid lines crisp

```css
.chart-grid {
  shape-rendering: crispEdges;
}
.chart-grid line {
  stroke: #ffffff1f;
  stroke-width: 1;
}
```

## Edge cases

- The keyword is case-insensitive in CSS: `crispedges` reaches the renderer as `crispEdges`.

## Limitations

- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead.

## Related

- [fill](fill.md)
