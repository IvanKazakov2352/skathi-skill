# @counter-style

> Defines a custom counter style for list markers and counters.

Source: https://skathi.land/css/at-counter-style/

- Kind: At-rule (At-rules)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@counter-style

## Examples

### Instead: draw custom list markers

```css
.checklist li {
  list-style: none;
}
.checklist li::before {
  content: "✓ ";
  color: #3fb950;
}
```

## Edge cases

- The whole block, rules inside included, is ignored with an advisory.

## Instead

Use `::before { content: "…" }`.

## Related

- [list-style-type](list-style-type.md)
