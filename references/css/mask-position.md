# mask-position

> Sets the position of each mask image.

Source: https://skathi.land/css/mask-position/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mask-position

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `center` | Supported | 0.2.0 |  |
| `10px 20%` | Supported | 0.2.0 |  |

## Examples

### Center an icon in a larger button

```css
.icon-button {
  width: 32px;
  height: 32px;
  background-color: currentColor;
  mask-image: url("icons/close.svg");
  mask-size: 16px 16px;
  mask-repeat: no-repeat;
  mask-position: center;
}
```

## Edge cases

- An offset from the right or bottom edge with a length (`right 4px`) sits flush against that edge; use a percentage or a `left`/`top` offset.

## Limitations

- SVG and raster `url()` images and gradients work.
- `url(#id)` references are not applied.
- A `position: fixed` descendant is not masked.

## Related

- [mask](mask.md)
- [mask-image](mask-image.md)
- [mask-repeat](mask-repeat.md)
- [mask-size](mask-size.md)
- [mask-mode](mask-mode.md)
- [mask-clip](mask-clip.md)
- [mask-origin](mask-origin.md)
- [mask-composite](mask-composite.md)
- [-webkit-mask](webkit-mask.md)
