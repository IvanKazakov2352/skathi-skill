# lh

> A length equal to the element's computed line height.

Source: https://skathi.land/css/unit-lh/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Behavior

- On `font-size` and `line-height`, `lh` uses the parent’s line height. With `line-height: normal`, it uses the font metrics used for text layout.
- For example, `height: calc(2lh + 4px)` reserves two lines and four extra pixels.

## Related

- [rlh](unit-rlh.md)
