# mask-repeat

> Sets how each mask image repeats.

Source: https://skathi.land/css/mask-repeat/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mask-repeat

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `repeat` | Supported | 0.2.0 |  |
| `no-repeat` | Supported | 0.2.0 |  |

## Examples

### Cut a row of stripes from a progress bar

```css
.segmented-bar {
  height: 8px;
  background: #22c55e;
  mask-image: url("patterns/segment.svg");
  mask-size: 20px 8px;
  mask-repeat: repeat-x;
  mask-position: 10px 0;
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
- [mask-size](mask-size.md)
- [mask-mode](mask-mode.md)
- [mask-clip](mask-clip.md)
- [mask-origin](mask-origin.md)
- [mask-composite](mask-composite.md)
- [-webkit-mask](webkit-mask.md)
