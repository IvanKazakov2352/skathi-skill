# rch

> A length equal to the advance width of the `0` glyph in the root element's font.

Source: https://skathi.land/css/unit-rch/

- Kind: Unit (Values and units)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Examples

### Give code columns a root-relative width

```css
.line-number {
  width: 5rch;
  text-align: right;
}
```

## Limitations

- Not measured from the root element's font: `1rch` is always half of `1rem`.

## Related

- [ch](unit-ch.md)
