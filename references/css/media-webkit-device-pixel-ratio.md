# @media (-webkit-device-pixel-ratio)

> Tests the device pixel ratio; the non-standard predecessor of `resolution`.

Source: https://skathi.land/css/media-webkit-device-pixel-ratio/

- Kind: Media feature (Media features)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@media/-webkit-device-pixel-ratio

## Examples

### Instead: load a sharper image on a high-density display

```css
@media (min-resolution: 2dppx) {
  .brand-logo {
    background-image: url(logo@2x.png);
  }
}
```

## Instead

Use `resolution` and `width`.

## Related

- [@media (resolution)](media-resolution.md)
