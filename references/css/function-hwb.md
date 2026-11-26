# hwb()

> Defines a color by its hue, whiteness and blackness.

Source: https://skathi.land/css/function-hwb/

- Kind: Function (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/hwb

## Behavior

- Works in every color property.

## Examples

### Mix a pale tag color from a hue

```css
.tag.neutral {
  background-color: hwb(210 90% 4%);
  color: hwb(210 30% 50%);
}
```

## Edge cases

- The color is computed in sRGB: `getComputedStyle(el).color` reports `rgb()`, so `hwb(120 0% 0%)` reads back as `rgb(0, 255, 0)`.

## Related

- [rgb()](function-rgb.md)
- [hsl()](function-hsl.md)
- [lab()](function-lab.md)
- [lch()](function-lch.md)
- [oklab()](function-oklab.md)
- [oklch()](function-oklch.md)
- [color()](function-color.md)
- [color-mix()](function-color-mix.md)
