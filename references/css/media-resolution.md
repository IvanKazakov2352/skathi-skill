# @media (resolution)

> Tests the pixel density of the output device.

Source: https://skathi.land/css/media-resolution/

- Kind: Media feature (Media features)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/resolution

## Behavior

- `dppx`, `dpi` and `dpcm` are supported.

## Examples

### Load a sharper image on a high-density display

```css
.brand-logo {
  width: 120px;
  height: 32px;
  background-image: url(logo.png);
  background-size: contain;
}

@media (min-resolution: 2dppx) {
  .brand-logo {
    background-image: url(logo@2x.png);
  }
}
```

### Re-render a canvas when the window moves to another display

`devicePixelRatio` has no change event; a query for the current density does, and each change needs a query for the new one.

```ts
let density = matchMedia("(resolution: " + devicePixelRatio + "dppx)");

function onDensityChange() {
  density.removeEventListener("change", onDensityChange);
  chart.redraw(devicePixelRatio);
  density = matchMedia("(resolution: " + devicePixelRatio + "dppx)");
  density.addEventListener("change", onDensityChange);
}

density.addEventListener("change", onDensityChange);
```

## Edge cases

- The value is the window's scale factor, `devicePixelRatio`: `2dppx` on a display scaled to 200%.
- `dpi` divides by 96 and `dpcm` converts through inches: `(min-resolution: 192dpi)` is `(min-resolution: 2dppx)`.
- `(resolution: 1.5dppx)` tests for exactly 1.5. The bare `(resolution)` always matches.
- A popout answers with its own window's scale factor.

## Related

- [@media (-webkit-device-pixel-ratio)](media-webkit-device-pixel-ratio.md)
