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

## Related

- [rgb()](function-rgb.md)
- [hsl()](function-hsl.md)
- [hwb()](function-hwb.md)
- [lab()](function-lab.md)
- [lch()](function-lch.md)
- [oklab()](function-oklab.md)
- [oklch()](function-oklch.md)
- [color-mix()](function-color-mix.md)
