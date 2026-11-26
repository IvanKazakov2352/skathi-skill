# Next-sibling combinator (`+`)

> Matches an element that directly follows another sibling.

Source: https://skathi.land/css/selector-next-sibling/

- Kind: Selector (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/Next-sibling_combinator

## Examples

### Tighten the hint under a field label

```css
.label + .hint {
  margin-top: 2px;
  color: #7d838c;
}
```

### Collapse repeated dividers

```css
.divider + .divider {
  display: none;
}
```

## Edge cases

- Text and comment nodes are skipped, so `.label + .hint` still matches when an off `v-if` sits between the two elements.

## Related

- [Subsequent-sibling combinator (`~`)](selector-subsequent-sibling.md)
