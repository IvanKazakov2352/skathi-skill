# Hex colors

> A color written as hexadecimal red, green, blue and optional alpha digits, such as `#ff8800`.

Source: https://skathi.land/css/hex-colors/

- Kind: Feature (Color)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/hex-color

## Examples

### Define a palette with an alpha overlay

```css
:root {
  --accent: #0969da;
  --accent-hover: #0550ae;
  --overlay: #0d111780;
}

.modal-backdrop {
  background-color: var(--overlay);
}
```

## Edge cases

- The 4- and 8-digit forms carry alpha, and `getComputedStyle(el).color` reports them as `rgba()`: `#0d111780` reads back as `rgba(13, 17, 23, 0.5)`.

## Related

- [rgb()](function-rgb.md)
