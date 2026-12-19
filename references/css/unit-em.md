# em

> A length relative to the element's font size.

Source: https://skathi.land/css/unit-em/

- Kind: Unit (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/length

## Examples

### Pad a badge in proportion to its text

Change the badge's `font-size` and the padding, radius and gap scale with it.

```css
.badge {
  font-size: 11px;
  padding: 0.25em 0.75em;
  border-radius: 1em;
  gap: 0.5em;
}
```

## Edge cases

- In `font-size`, `em` is the parent's font size; in every other property it is the element's own, after its `font-size` applies.
- A `:hover` rule that changes `font-size` also moves the hovered element's `em`-based padding and margins.
- An untyped custom property holding `2em` resolves where `var()` reads it. A registered `<length>` computes where the property is set.
- In a media query, `1em` uses the initial font size of 16px.

## Related

- [rem](unit-rem.md)
