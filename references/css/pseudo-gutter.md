# ::gutter

> Skathi: styles the gutter column of an `<sk-editor>`; `::gutter(name)` styles the gutter of lines with that line decoration.

Source: https://skathi.land/css/pseudo-gutter/

- Kind: Pseudo-element (Selectors)
- Status in Skathi: Supported since 0.8.0
- Platforms: Windows: supported, macOS: supported, Linux: supported

## Behavior

- `::gutter` takes background, color, font, horizontal padding, `border-right`, `width` and `min-width` (the whole column, padding and border included); `display: none` hides the gutter.
- `::gutter(name)` takes background, color, font weight and style.
- The gutter shows when there is a `::gutter` or `::line-number` rule, or a line decoration has gutter text. It does not scroll sideways.

## Related

- [::line-number](pseudo-line-number.md)
- [::decoration()](pseudo-decoration.md)
