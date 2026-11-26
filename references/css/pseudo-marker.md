# ::marker

> Selects the marker box of a list item.

Source: https://skathi.land/css/pseudo-marker/

- Kind: Pseudo-element (Generated content and lists)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::marker

## Examples

### Instead: colour the bullets of a tips list

```css
.tips li {
  display: flex;
  gap: 6px;
  list-style-type: none;
}
.tips li::before {
  content: "•";
  color: #1a73e8;
}
```

## Edge cases

- A rule with a `::marker` selector is dropped, with an advisory.

## Instead

Use `::before { content: "…" }`.

## Related

- [list-style-type](list-style-type.md)
- [::before](pseudo-before.md)
