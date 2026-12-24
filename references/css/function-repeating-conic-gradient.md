# repeating-conic-gradient()

> Creates a conic gradient that repeats to fill its area.

Source: https://skathi.land/css/function-repeating-conic-gradient/

- Kind: Function (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/gradient/repeating-conic-gradient

## Behavior

- Color hints and two-position color stops are supported.
- Choose `in srgb`, `srgb-linear`, `lab`, `oklab`, `lch`, `oklch`, `hsl` or `hwb`. Polar spaces take `shorter hue`, `longer hue`, `increasing hue` or `decreasing hue`.

## Examples

### Show a checkerboard behind a transparent image

The pattern tiles because `background-size` gives both axes.

```css
.image-preview {
  background: repeating-conic-gradient(#d4d4d8 0 25%, #ffffff 0 50%);
  background-size: 16px 16px;
}
```

## Related

- [linear-gradient()](function-linear-gradient.md)
- [radial-gradient()](function-radial-gradient.md)
- [conic-gradient()](function-conic-gradient.md)
- [repeating-linear-gradient()](function-repeating-linear-gradient.md)
- [repeating-radial-gradient()](function-repeating-radial-gradient.md)
- [mesh-gradient()](function-mesh-gradient.md)
