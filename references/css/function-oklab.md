# oklab()

> Defines a color in the perceptual Oklab color space.

Source: https://skathi.land/css/function-oklab/

- Kind: Function (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/oklab

## Behavior

- Works in every color property.

## Examples

### Step neutral surfaces by perceived lightness

```css
.surface-1 {
  background-color: oklab(0.97 0 0);
}

.surface-2 {
  background-color: oklab(0.93 0 0);
}
```

## Edge cases

- `oklab(0.5 0 0)` paints `rgb(99, 99, 99)`, and `getComputedStyle(el).color` reports the `rgb()` value.

## Related

- [rgb()](function-rgb.md)
- [hsl()](function-hsl.md)
- [hwb()](function-hwb.md)
- [lab()](function-lab.md)
- [lch()](function-lch.md)
- [oklch()](function-oklch.md)
- [color()](function-color.md)
- [color-mix()](function-color-mix.md)
