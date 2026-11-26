# :not()

> Matches elements that do not match any of the selectors given.

Source: https://skathi.land/css/pseudo-not/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:not

## Examples

### Draw separators between menu items

```css
.menu-item:not(:last-child) {
  border-bottom: 1px solid #2b2f36;
}
```

### Give hover feedback only to buttons that are not disabled

```css
.btn:not(:disabled):hover {
  background-color: #2b2f36;
}
```

## Edge cases

- A user-action state inside, as in `:not(:hover)`, drops the rule with an advisory in a stylesheet, but works in `matches()` and `querySelector()`, which read the live state.

## Related

- [:is()](pseudo-is.md)
- [:where()](pseudo-where.md)
