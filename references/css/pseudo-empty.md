# :empty

> Matches elements that have no children.

Source: https://skathi.land/css/pseudo-empty/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:empty

## Examples

### Show a message when a result list has no items

```css
.results:empty::before {
  content: "No matches";
  color: #7d838c;
}
```

### Hide a badge that has no count

```css
.badge:empty {
  display: none;
}
```

## Edge cases

- Comments and empty text nodes, which Vue leaves for an off `v-if` or an empty `v-for`, do not count, so the parent stays `:empty`. Whitespace-only text does count.
- A text child gaining its first character, or losing its last, restyles the parent.
