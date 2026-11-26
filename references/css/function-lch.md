# lch()

> Defines a color in the CIE LCH color space by lightness, chroma and hue.

Source: https://skathi.land/css/function-lch/

- Kind: Function (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/lch

## Behavior

- Works in every color property.

## Examples

### Color calendar events at one lightness and chroma

```css
.calendar-event.work {
  background-color: lch(85% 30 250);
}

.calendar-event.personal {
  background-color: lch(85% 30 140);
}

.calendar-event.travel {
  background-color: lch(85% 30 40);
}
```

## Edge cases

- An alpha after `/` is kept: `lch(54.29% 106.84 40.85 / 50%)` paints `rgb(255 0 0 / 50%)`.
- `getComputedStyle(el).color` reports the sRGB result as `rgb()` or `rgba()`.

## Related

- [rgb()](function-rgb.md)
- [hsl()](function-hsl.md)
- [hwb()](function-hwb.md)
- [lab()](function-lab.md)
- [oklab()](function-oklab.md)
- [oklch()](function-oklch.md)
- [color()](function-color.md)
- [color-mix()](function-color-mix.md)
