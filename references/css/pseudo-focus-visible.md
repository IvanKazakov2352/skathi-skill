# :focus-visible

> Matches the focused element when focus should be shown, such as after keyboard navigation.

Source: https://skathi.land/css/pseudo-focus-visible/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:focus-visible

## Examples

### Show a focus ring for keyboard users only

```css
.btn:focus-visible {
  outline: 2px solid #4c8dff;
  outline-offset: 2px;
}
```

## Edge cases

- A button focused by a click does not match; the same button reached with Tab does.
- A `<textarea>`, or an `<input>` of a text type such as `text`, `search`, `email` or `password`, matches whenever it has focus, a click included, as in Chromium.

## Limitations

- Not supported inside `:not()`, `:is()`, `:where()` or `:has()`.

## Related

- [:hover](pseudo-hover.md)
- [:active](pseudo-active.md)
- [:focus](pseudo-focus.md)
- [:focus-within](pseudo-focus-within.md)
- [State on an ancestor compound](selector-ancestor-state.md)
