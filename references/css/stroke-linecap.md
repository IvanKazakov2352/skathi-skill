# stroke-linecap

> Sets the shape drawn at the ends of open SVG paths.

Source: https://skathi.land/css/stroke-linecap/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/stroke-linecap

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `round` | Supported | 0.2.0 |  |
| `butt` | Supported | 0.2.0 |  |

## Examples

### Round the ends of a sparkline

```css
.sparkline {
  fill: none;
  stroke: #34c759;
  stroke-width: 2;
  stroke-linecap: round;
}
```

## Limitations

- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead.

## Related

- [stroke](stroke.md)
