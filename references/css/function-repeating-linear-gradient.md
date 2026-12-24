# repeating-linear-gradient()

> Creates a linear gradient that repeats to fill its area.

Source: https://skathi.land/css/function-repeating-linear-gradient/

- Kind: Function (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/gradient/repeating-linear-gradient

## Behavior

- Color hints and two-position color stops are supported.
- Choose `in srgb`, `srgb-linear`, `lab`, `oklab`, `lch`, `oklch`, `hsl` or `hwb`. Polar spaces take `shorter hue`, `longer hue`, `increasing hue` or `decreasing hue`.

## Examples

### Stripe a placeholder for a loading upload

```css
.upload-pending {
  height: 8px;
  border-radius: 4px;
  background: repeating-linear-gradient(45deg, #3b82f6 0 8px, #60a5fa 8px 16px);
}
```

### Draw a ruler's tick marks

```css
.ruler {
  height: 12px;
  background: repeating-linear-gradient(90deg, #64748b 0 1px, transparent 1px 10px);
}
```

## Related

- [linear-gradient()](function-linear-gradient.md)
- [radial-gradient()](function-radial-gradient.md)
- [conic-gradient()](function-conic-gradient.md)
- [repeating-radial-gradient()](function-repeating-radial-gradient.md)
- [repeating-conic-gradient()](function-repeating-conic-gradient.md)
- [mesh-gradient()](function-mesh-gradient.md)
