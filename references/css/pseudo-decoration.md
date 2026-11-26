# ::decoration()

> Skathi: styles the text under a named decoration of an `<sk-editor>`.

Source: https://skathi.land/css/pseudo-decoration/

- Kind: Pseudo-element (Selectors)
- Status in Skathi: Supported since 0.8.0
- Platforms: Windows: supported, macOS: supported, Linux: supported

## Behavior

- Only properties that do not move glyphs apply: color, background, `border-radius`, underline and line-through.
- A rounded background over several rows rounds only its outer ends, as `box-decoration-break: slice` does.

## Limitations

- `border-radius` takes lengths; a percentage is ignored.

## Related

- [::mark()](pseudo-mark.md)
- [::line()](pseudo-line.md)
- [::gutter](pseudo-gutter.md)
