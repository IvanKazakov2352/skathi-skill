# :hover

> Matches an element the pointer is over.

Source: https://skathi.land/css/pseudo-hover/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:hover

## Examples

### Fade in a row highlight under the pointer

```css
.row {
  background-color: transparent;
  transition: background-color 120ms ease-out;
}
.row:hover {
  background-color: #23262c;
}
```

### Open a dropdown while the pointer is over its menu

The dropdown is laid out below `.menu`, outside its box, but as a DOM child it keeps `.menu` hovered.

```css
.menu {
  position: relative;
}
.menu .dropdown {
  display: none;
  position: absolute;
  top: 100%;
  left: 0;
}
.menu:hover .dropdown {
  display: flex;
  flex-direction: column;
}
```

## Edge cases

- A `transition` declared inside the `:hover` rule is ignored with an advisory. Declare it on the base rule, as in the first example; the change then interpolates both ways.
- A custom property set on hover also updates `var()` in base rules and on descendants that inherit it. Moving the pointer away restores the value from the cascade.
- `:hover` is the topmost element under the pointer and its DOM ancestors. An overlay on top takes the hover even if it listens for nothing.
- `pointer-events: none` keeps an element from being hit, not from being hovered: it is still `:hover` while a descendant that takes pointer events is under the pointer.
- `.btn:hover:focus` applies only while both states hold. When rules on several states apply at once, importance, specificity and source order decide between them as in a browser, so `#form input:focus { outline: none }` outweighs `:focus-visible { outline: 2px solid }`.
- When content moves under a still pointer, `:hover` catches up within about 100 ms.

## Limitations

- Not supported inside `:not()`, `:is()`, `:where()` or `:has()`.

## Related

- [:active](pseudo-active.md)
- [:focus](pseudo-focus.md)
- [:focus-visible](pseudo-focus-visible.md)
- [:focus-within](pseudo-focus-within.md)
- [State on an ancestor compound](selector-ancestor-state.md)
