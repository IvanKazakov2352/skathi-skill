# :valid

> Matches a valid control or a form or fieldset with no invalid controls.

Source: https://skathi.land/css/pseudo-valid/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:valid

## Examples

### Highlight a complete fieldset

```css
fieldset:valid {
  border-color: #3fb950;
}
```

## Edge cases

- Disabled controls do not affect a form's validity.
