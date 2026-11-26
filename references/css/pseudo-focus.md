# :focus

> Matches the element that has focus.

Source: https://skathi.land/css/pseudo-focus/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:focus

## Examples

### Highlight the field that has focus

```css
.field {
  border: 1px solid #3a3f47;
  outline: none;
}
.field:focus {
  border-color: #4c8dff;
}
```

## Edge cases

- `focus()` on an element inside a `visibility: hidden` or `display: none` box leaves focus where it was, so `:focus` does not move to it.
- A `transition` on the base rule does not animate the change into `:focus`; the style applies at once.
- Each window keeps its own focus: in `matches()`, a field focused in a popout is `:focus` while the main window's focused element still is too.

## Limitations

- Not supported inside `:not()`, `:is()`, `:where()` or `:has()`.

## Related

- [:hover](pseudo-hover.md)
- [:active](pseudo-active.md)
- [:focus-visible](pseudo-focus-visible.md)
- [:focus-within](pseudo-focus-within.md)
- [State on an ancestor compound](selector-ancestor-state.md)
