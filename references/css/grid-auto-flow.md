# grid-auto-flow

> Sets how grid items without an explicit position are placed, including the `dense` packing.

Source: https://skathi.land/css/grid-auto-flow/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/grid-auto-flow

## Behavior

- `dense` is supported.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `row` | Supported | 0.2.0 |  |
| `column` | Supported | 0.2.0 |  |
| `dense` | Supported | 0.2.0 |  |

## Examples

### Fill the holes a wide tile leaves in a gallery

With `dense`, a later small tile moves up into a gap that a wide tile could not fill.

```css
.gallery {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-auto-rows: 120px;
  grid-auto-flow: row dense;
}
.gallery .wide {
  grid-column: span 2;
}
```

### Lay a timeline out left to right

```css
.timeline {
  display: grid;
  grid-auto-flow: column;
  grid-auto-columns: 160px;
  overflow-x: auto;
}
```

## Related

- [grid-auto-rows](grid-auto-rows.md)
- [grid-auto-columns](grid-auto-columns.md)
