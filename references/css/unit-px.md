# px

> An absolute length unit: one CSS pixel.

Source: https://skathi.land/css/unit-px/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Examples

### Draw a hairline divider

```css
.divider {
  height: 1px;
  background-color: #ffffff1f;
}
```

## Edge cases

- A CSS pixel is not a device pixel: on a display scaled to 150%, `1px` covers 1.5 device pixels and `(resolution: 1.5dppx)` matches.

## Related

- [em](unit-em.md)
- [rem](unit-rem.md)
