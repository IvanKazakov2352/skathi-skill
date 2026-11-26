# :active

> Matches an element that is being activated, for example while it is pressed.

Source: https://skathi.land/css/pseudo-active/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:active

## Examples

### Give a button press feedback

```css
.btn {
  background-color: #2b6ff3;
}
.btn:active {
  background-color: #1f5ad1;
  transform: scale(0.97);
}
```

## Edge cases

- It matches the pressed element and its ancestors until the button is released.
- A `transition` on the base rule does not animate the change into or out of `:active`; only `:hover` changes interpolate.
- An element with `pointer-events: none` never shows its `:active` style.

## Limitations

- Not supported inside `:not()`, `:is()`, `:where()` or `:has()`.

## Related

- [:hover](pseudo-hover.md)
- [:focus](pseudo-focus.md)
- [:focus-visible](pseudo-focus-visible.md)
- [:focus-within](pseudo-focus-within.md)
- [State on an ancestor compound](selector-ancestor-state.md)
