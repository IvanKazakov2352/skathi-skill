# :where()

> Matches any supported argument with zero specificity and ignores invalid alternatives.

Source: https://skathi.land/css/pseudo-where/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:where

## Examples

### Ship component defaults that any class overrides

`.compact` wins wherever it appears in the sheet, because `:where(.btn)` adds no specificity.

```css
.compact {
  padding: 2px 8px;
}
:where(.btn) {
  padding: 6px 12px;
  border-radius: 6px;
}
```

## Related

- [:is()](pseudo-is.md)
- [:not()](pseudo-not.md)
