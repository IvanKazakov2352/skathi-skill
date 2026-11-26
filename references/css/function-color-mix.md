# color-mix()

> Mixes two colors in a given color space.

Source: https://skathi.land/css/function-color-mix/

- Kind: Function (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/color_value/color-mix

## Examples

### Derive hover and border shades from one accent

```css
:root {
  --accent: #0969da;
}

.primary-button {
  background-color: var(--accent);
  border: 1px solid color-mix(in oklab, var(--accent), black 20%);
}

.primary-button:hover {
  background-color: color-mix(in oklab, var(--accent), white 15%);
}
```

### Make a toast's background translucent

```css
.toast {
  color: #fff;
  background-color: color-mix(in srgb, #1f2328 85%, transparent);
}
```

## Edge cases

- Mixing with `transparent` keeps the other color's hue and lowers only the alpha: `color-mix(in srgb, red 25%, transparent)` is `rgb(255 0 0 / 25%)`.
- `currentColor` inside it resolves against the element's own `color` and follows changes to it; in the `color` property it is the parent's.
- `var()` arguments are substituted per element before the mix is computed.

## Related

- [Relative colors](feature-relative-colors.md)
