# ::marker

> Styles the text of the list marker on a li element.

Source: https://skathi.land/css/pseudo-marker/

- Kind: Pseudo-element (Generated content and lists)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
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

## Related

- [list-style-type](list-style-type.md)
- [::before](pseudo-before.md)
