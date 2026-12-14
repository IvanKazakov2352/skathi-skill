# mask

> Hides parts of an element with images or gradients, setting every mask property in one declaration.

Source: https://skathi.land/css/mask/

- Kind: Shorthand (Effects)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/mask

## Behavior

- `url(#id)` references to an SVG `<mask>` are not applied; fixed-position descendants escape the mask.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 |  |
| `url(a.png) center / contain no-repeat` | Supported | 0.2.0 |  |

## Examples

### Tint an SVG icon with the text color

The icon takes the element's `color`, so one SVG serves every color.

```css
.icon-settings {
  width: 20px;
  height: 20px;
  background-color: currentColor;
  mask: url("icons/settings.svg") center / contain no-repeat;
}
```

### Fade the edge of a scrolling list

```css
.chat-history {
  overflow-y: auto;
  mask: linear-gradient(to bottom, transparent, #000 24px);
}
```

## Edge cases

- The mask cuts the element's children too.
- A mask `url()` that fails to load counts as transparent, as in a browser, so the element is hidden there; an advisory names the URL.
- A masked element makes a stacking context.
- A layer that would need too many tiles to cover the box is left out with an advisory, which hides the element there.

## Limitations

- SVG and raster `url()` images and gradients work.
- `url(#id)` references are not applied.
- A `position: fixed` descendant is not masked.

## Related

- [mask-image](mask-image.md)
- [mask-position](mask-position.md)
- [mask-repeat](mask-repeat.md)
- [mask-size](mask-size.md)
- [mask-mode](mask-mode.md)
- [mask-clip](mask-clip.md)
- [mask-origin](mask-origin.md)
- [mask-composite](mask-composite.md)
- [-webkit-mask](webkit-mask.md)
