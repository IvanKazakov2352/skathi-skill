# mask-clip

> Sets the area a mask applies to.

Source: https://skathi.land/css/mask-clip/

- Kind: Property (Effects)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mask-clip

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `border-box` | Supported | 0.2.0 |  |
| `padding-box` | Supported | 0.2.0 |  |
| `content-box` | Supported | 0.2.0 |  |
| `no-clip` | Supported | 0.2.0 |  |

## Examples

### Paint a background only in the border ring

```css
.gradient-border {
  position: absolute;
  inset: 0;
  padding: 3px;
  border-radius: inherit;
  background: linear-gradient(90deg, #f472b6, #818cf8);
  mask-image: linear-gradient(#fff 0 0), linear-gradient(#fff 0 0);
  mask-clip: content-box, border-box;
  mask-composite: exclude;
}
```

## Edge cases

- Outside the gradient-border ring, a value other than `border-box` prints an advisory.

## Related

- [mask](mask.md)
- [mask-origin](mask-origin.md)
