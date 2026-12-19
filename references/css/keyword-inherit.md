# inherit

> Makes a property take its value from the parent element.

Source: https://skathi.land/css/keyword-inherit/

- Kind: Feature (Values and units)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/inherit

## Behavior

- Works on `background-color`, `outline-color`, `border-color` and its sides, `border-radius` and its corners, on custom properties, and on properties that inherit anyway, such as `color` and `font-size`.

## Examples

### Make links take the color of their text

```css
.notice {
  color: #ffcc00;
}
.notice a {
  color: inherit;
}
```

### Round a header to its card's corners

```css
.card {
  border-radius: 12px;
  overflow: hidden;
}
.card-header {
  border-top-left-radius: inherit;
  border-top-right-radius: inherit;
}
```

## Edge cases

- `border-radius: inherit` copies the parent's corners, and an `::after` box takes its host's. A percentage stays a percentage of the child's own box.
- `border-radius: inherit` in a `:hover`, `:focus` or `:active` rule is not applied, with an advisory: inheritance reaches the base style only.
- A later rule's own value still beats an earlier `inherit`.

## Limitations

- For other non-inherited properties, write the parent's value directly.

## Related

- [initial](keyword-initial.md)
- [unset](keyword-unset.md)
- [revert](keyword-revert.md)
