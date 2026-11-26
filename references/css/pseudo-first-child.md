# :first-child

> Matches an element that is the first of its siblings.

Source: https://skathi.land/css/pseudo-first-child/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:first-child

## Examples

### Drop the top border of the first list row

```css
.list-row {
  border-top: 1px solid #2b2f36;
}
.list-row:first-child {
  border-top: none;
}
```

## Edge cases

- Text and comment nodes are skipped, so the comment an off `v-if` leaves before the first row does not stop it from matching.
