# transparent

> A fully transparent color.

Source: https://skathi.land/css/keyword-transparent/

- Kind: Feature (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value

## Examples

### Fade a search hit's highlight in

```css
.search-hit {
  background-color: transparent;
  transition: background-color 300ms ease-out;
}

.search-hit.current {
  background-color: #fff8c5;
}
```

## Edge cases

- Transitions interpolate with premultiplied alpha, so a fade between `transparent` and a color has no dark midpoint.
- `color-mix(in srgb, red 25%, transparent)` keeps the red and lowers only the alpha, giving `rgb(255 0 0 / 25%)`.
