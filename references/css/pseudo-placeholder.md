# ::placeholder

> Selects the placeholder text of an input or textarea.

Source: https://skathi.land/css/pseudo-placeholder/

- Kind: Pseudo-element (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/::placeholder

## Examples

### Soften the placeholder of a search field

```css
.search-input::placeholder {
  color: #7d838c;
}
```

## Edge cases

- Only `color` applies. Without a rule, the placeholder is the input's text color at 45% opacity.
- A state before it, as in `input:focus::placeholder`, drops the rule with an advisory.

## Related

- [:placeholder-shown](pseudo-placeholder-shown.md)
