# oklch()

> Defines a color in the perceptual Oklab color space by lightness, chroma and hue.

Source: https://skathi.land/css/function-oklch/

- Kind: Function (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/oklch

## Behavior

- Works in every color property.

## Examples

### Build an accent scale with even perceived steps

```css
:root {
  --accent-300: oklch(80% 0.12 255);
  --accent-500: oklch(62% 0.18 255);
  --accent-700: oklch(45% 0.16 255);
}

.primary-button {
  background-color: var(--accent-500);
}

.primary-button:hover {
  background-color: var(--accent-700);
}
```

## Edge cases

- A chroma outside sRGB is clipped per channel, so a too-vivid `oklch(90% 0.4 145)` still paints a bright green.
- `getComputedStyle(el).color` reports the sRGB result as `rgb()` or `rgba()`, not `oklch()`.

## Related

- [rgb()](function-rgb.md)
- [hsl()](function-hsl.md)
- [hwb()](function-hwb.md)
- [lab()](function-lab.md)
- [lch()](function-lch.md)
- [oklab()](function-oklab.md)
- [color()](function-color.md)
- [color-mix()](function-color-mix.md)
