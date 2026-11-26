# lab()

> Defines a color in the CIE Lab color space.

Source: https://skathi.land/css/function-lab/

- Kind: Function (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/lab

## Behavior

- Works in every color property.

## Examples

### Match a brand color specified in CIE Lab

```css
.brand-mark {
  color: lab(54.29% 80.82 69.91);
  border-bottom: 2px solid lab(54.29% 80.82 69.91 / 40%);
}
```

## Edge cases

- It is converted to sRGB and clipped per channel: `lab(54.29% 80.82 69.91)` paints `rgb(255, 0, 0)`, and `getComputedStyle(el).color` reports that `rgb()`.

## Related

- [rgb()](function-rgb.md)
- [hsl()](function-hsl.md)
- [hwb()](function-hwb.md)
- [lch()](function-lch.md)
- [oklab()](function-oklab.md)
- [oklch()](function-oklch.md)
- [color()](function-color.md)
- [color-mix()](function-color-mix.md)
