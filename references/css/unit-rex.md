# rex

> A length equal to the x-height of the root element's font.

Source: https://skathi.land/css/unit-rex/

- Kind: Unit (Values and units)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Examples

### Space inline icons by a root-relative amount

```css
.inline-icon {
  width: 2rex;
  height: 2rex;
  margin-right: 1rex;
}
```

## Limitations

- Not measured from the root element's font: `1rex` is always half of `1rem`.

## Related

- [ex](unit-ex.md)
