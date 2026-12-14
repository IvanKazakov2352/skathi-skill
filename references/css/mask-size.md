# mask-size

> Sets the size of each mask image.

Source: https://skathi.land/css/mask-size/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mask-size

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `contain` | Supported | 0.2.0 |  |
| `16px 16px` | Supported | 0.2.0 |  |

## Examples

### Fit a status glyph inside its badge

```css
.badge-check {
  width: 18px;
  height: 18px;
  background: #2563eb;
  mask: url("icons/check-circle.svg") center / 18px 18px no-repeat;
}
```

## Limitations

- SVG and raster `url()` images and gradients work.
- `url(#id)` references are not applied.
- A `position: fixed` descendant is not masked.

## Related

- [mask](mask.md)
- [mask-image](mask-image.md)
- [mask-position](mask-position.md)
- [mask-repeat](mask-repeat.md)
- [mask-mode](mask-mode.md)
- [mask-clip](mask-clip.md)
- [mask-origin](mask-origin.md)
- [mask-composite](mask-composite.md)
- [-webkit-mask](webkit-mask.md)
