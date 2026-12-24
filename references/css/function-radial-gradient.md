# radial-gradient()

> Creates an image of colors that radiate from an origin.

Source: https://skathi.land/css/function-radial-gradient/

- Kind: Function (Backgrounds and borders)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/gradient/radial-gradient

## Behavior

- Color hints and two-position color stops are supported.
- Choose `in srgb`, `srgb-linear`, `lab`, `oklab`, `lch`, `oklch`, `hsl` or `hwb`. Polar spaces take `shorter hue`, `longer hue`, `increasing hue` or `decreasing hue`.

## Examples

### Add a soft spotlight behind a dialog

```css
.dialog-backdrop {
  position: fixed;
  inset: 0;
  background: radial-gradient(circle at 50% 40%, rgb(59 130 246 / 0.25), transparent 60%), #0b1120;
}
```

### Draw a round avatar placeholder

```css
.avatar-placeholder {
  width: 40px;
  height: 40px;
  border-radius: 50%;
  background: radial-gradient(circle 14px at 50% 38%, #94a3b8 98%, transparent), #e2e8f0;
}
```

## Edge cases

- An ellipse size that mixes a percentage and a length (`radial-gradient(40% 60px, …)`) draws as `farthest-corner`.
- A center written as a far-edge offset with a length (`at right 10px center`) sits flush against that edge; a percentage offset is exact.

## Related

- [linear-gradient()](function-linear-gradient.md)
- [conic-gradient()](function-conic-gradient.md)
- [repeating-linear-gradient()](function-repeating-linear-gradient.md)
- [repeating-radial-gradient()](function-repeating-radial-gradient.md)
- [repeating-conic-gradient()](function-repeating-conic-gradient.md)
- [mesh-gradient()](function-mesh-gradient.md)
