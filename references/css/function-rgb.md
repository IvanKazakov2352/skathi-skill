# rgb()

> Defines a color by its red, green and blue channels and an optional alpha.

Source: https://skathi.land/css/function-rgb/

- Kind: Function (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/rgb

## Examples

### Tint hovered and selected rows

```css
.list-row:hover {
  background-color: rgb(9 105 218 / 8%);
}

.list-row.selected {
  background-color: rgba(9, 105, 218, 0.16);
}
```

## Edge cases

- `getComputedStyle(el).color` rounds the alpha to two decimals: `rgb(0 0 0 / 0.125)` reads back as `rgba(0, 0, 0, 0.13)`.

## Related

- [hsl()](function-hsl.md)
- [hwb()](function-hwb.md)
- [lab()](function-lab.md)
- [lch()](function-lch.md)
- [oklab()](function-oklab.md)
- [oklch()](function-oklch.md)
- [color()](function-color.md)
- [color-mix()](function-color-mix.md)
