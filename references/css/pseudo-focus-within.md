# :focus-within

> Matches an element that has focus or contains the focused element.

Source: https://skathi.land/css/pseudo-focus-within/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:focus-within

## Examples

### Highlight a search box while its input has focus

```css
.search {
  border: 1px solid #3a3f47;
  border-radius: 8px;
}
.search:focus-within {
  border-color: #4c8dff;
  box-shadow: 0 0 0 3px rgb(76 141 255 / 0.25);
}
```

## Edge cases

- It stops at the window's root: while focus is in a popout, the elements above the popout's root in the main window do not match.

## Limitations

- Not supported inside `:not()`, `:is()`, `:where()` or `:has()`.

## Related

- [:hover](pseudo-hover.md)
- [:active](pseudo-active.md)
- [:focus](pseudo-focus.md)
- [:focus-visible](pseudo-focus-visible.md)
- [State on an ancestor compound](selector-ancestor-state.md)
