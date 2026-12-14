# stroke-miterlimit

> Sets the limit on the length of a mitered join before it is beveled.

Source: https://skathi.land/css/stroke-miterlimit/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/stroke-miterlimit

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `4` | Supported | 0.2.0 |  |

## Examples

### Keep sharp chevrons pointed

With the default limit of 4, a narrow chevron's tip is beveled.

```css
.chevron {
  fill: none;
  stroke: currentColor;
  stroke-width: 2;
  stroke-linejoin: miter;
  stroke-miterlimit: 10;
}
```

## Limitations

- Not applied from a `:hover`, `:focus`, `:active` or ancestor-state rule, with an advisory; toggle a class instead.

## Related

- [stroke](stroke.md)
