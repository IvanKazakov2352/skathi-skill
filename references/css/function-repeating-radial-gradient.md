# repeating-radial-gradient()

> Creates a radial gradient that repeats to fill its area.

Source: https://skathi.land/css/function-repeating-radial-gradient/

- Kind: Function (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/gradient/repeating-radial-gradient

## Behavior

- Color hints and two-position color stops are supported.
- Choose `in srgb`, `srgb-linear`, `lab`, `oklab`, `lch`, `oklch`, `hsl` or `hwb`. Polar spaces take `shorter hue`, `longer hue`, `increasing hue` or `decreasing hue`.

## Examples

### Draw concentric rings behind a call avatar

```css
.calling {
  width: 160px;
  height: 160px;
  border-radius: 50%;
  background: repeating-radial-gradient(circle, rgb(34 197 94 / 0.25) 0 6px, transparent 6px 18px);
}
```

## Related

- [linear-gradient()](function-linear-gradient.md)
- [radial-gradient()](function-radial-gradient.md)
- [conic-gradient()](function-conic-gradient.md)
- [repeating-linear-gradient()](function-repeating-linear-gradient.md)
- [repeating-conic-gradient()](function-repeating-conic-gradient.md)
- [mesh-gradient()](function-mesh-gradient.md)
