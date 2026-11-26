# hsl()

> Defines a color by its hue, saturation and lightness and an optional alpha.

Source: https://skathi.land/css/function-hsl/

- Kind: Function (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/hsl

## Examples

### Derive hover and pressed shades by lightness

```css
.primary-button {
  background-color: hsl(212 92% 45%);
}

.primary-button:hover {
  background-color: hsl(212 92% 38%);
}

.primary-button:active {
  background-color: hsl(212 92% 32%);
}
```

## Edge cases

- The color is computed in sRGB: `getComputedStyle(el).color` reports `rgb()`, not `hsl()`.

## Related

- [rgb()](function-rgb.md)
- [hwb()](function-hwb.md)
