# mask-image

> Sets the images or gradients used as an element's mask layers.

Source: https://skathi.land/css/mask-image/

- Kind: Property (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mask-image

## Behavior

- `url(#id)` references to an SVG `<mask>` are not applied.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `url(a.png)` | Supported | 0.2.0 |  |
| `linear-gradient(#000, transparent)` | Supported | 0.2.0 |  |
| `mesh-gradient(2 2, #000, #000, #0000, #0000)` | Supported | 0.2.0 |  |

## Examples

### Replace an icon font with masked SVGs

```css
.menu-item::before {
  content: "";
  display: block;
  width: 16px;
  height: 16px;
  background: currentColor;
  mask-image: url("icons/chevron.svg");
  mask-size: contain;
  mask-repeat: no-repeat;
}
```

### Fade the bottom of a collapsed preview

```css
.note-preview {
  max-height: 120px;
  overflow: hidden;
  mask-image: linear-gradient(to bottom, #000 50%, transparent);
}
```

## Edge cases

- A masked SVG stays sharp under `transform: scale()`.
- A gradient mask tiles only when `mask-size` gives both axes; otherwise it covers the box once.
- The layers of a mask with a `mesh-gradient()` add up in one `mask-mode` inside the box. Another `mask-composite`, mixed modes and `mask-clip: no-clip` give an advisory.

## Limitations

- SVG and raster `url()` images and gradients work.
- `url(#id)` references are not applied.
- A `position: fixed` descendant is not masked.

## Related

- [mask](mask.md)
- [mask-position](mask-position.md)
- [mask-repeat](mask-repeat.md)
- [mask-size](mask-size.md)
- [mask-mode](mask-mode.md)
- [mask-clip](mask-clip.md)
- [mask-origin](mask-origin.md)
- [mask-composite](mask-composite.md)
- [-webkit-mask](webkit-mask.md)
