# ch

> A length equal to the advance width of the `0` glyph in the element's font.

Source: https://skathi.land/css/unit-ch/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Examples

### Size a field to the value it holds

Padding sits inside the width, so the `16px` makes room for it.

```css
.zip-code {
  width: calc(6ch + 16px);
  padding: 0 8px;
  font-variant-numeric: tabular-nums;
}
```

## Edge cases

- `ch` is measured from the `0` glyph of the element's own font at its own size, so it changes with `font-family` as well as `font-size`.
- When the font cannot be measured, `1ch` falls back to `0.5em`.

## Related

- [rch](unit-rch.md)
