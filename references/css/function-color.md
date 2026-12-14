# color()

> Defines a color in a named color space such as `display-p3` or `srgb`.

Source: https://skathi.land/css/function-color/

- Kind: Function (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/color

## Behavior

- Works in every color property.

## Examples

### Write colors in named color spaces

The Display P3 color paints as its clipped sRGB equivalent.

```css
.live-indicator {
  background-color: color(display-p3 1 0.2 0.1);
}

.chart-line {
  stroke: color(srgb 0 0.5 1);
}
```

## Edge cases

- Wide-gamut spaces are converted to sRGB and clipped per channel: `color(display-p3 1 0 0)` paints sRGB red.
- `srgb-linear` works: `color(srgb-linear 0.2158 0.2158 0.2158)` is `rgb(128, 128, 128)`.
- `srgb` and `srgb-linear` keep channels above 1 as light above SDR white, up to 16 times it: `srgb-linear` in linear multiples of it (`color(srgb-linear 4 4 4)` is four times SDR white), `srgb` through the sRGB curve. They show above white only while the window draws HDR, as far as the element's `dynamic-range-limit` and the display allow, and clip at white otherwise.
- A `color-mix()` in `srgb-linear`, and a relative color in `srgb` or `srgb-linear`, compute to `color()` and keep that light too. Every other form of a color, `color()` in other spaces included, clips at SDR white, and `sk check` reports it (SK4009).
- A transition or animation to or from a color above SDR white interpolates in encoded sRGB, channel by channel.
- `getComputedStyle` reports a color above SDR white as `color(srgb r g b)`.

## Related

- [rgb()](function-rgb.md)
- [hsl()](function-hsl.md)
- [hwb()](function-hwb.md)
- [lab()](function-lab.md)
- [lch()](function-lch.md)
- [oklab()](function-oklab.md)
- [oklch()](function-oklch.md)
- [color-mix()](function-color-mix.md)
