# :invalid

> Matches an invalid control or its form or fieldset.

Source: https://skathi.land/css/pseudo-invalid/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:invalid

## Examples

### Flag a field as soon as its value is invalid

```css
input:invalid {
  border-color: #ff5c5c;
}
```

## Edge cases

- An empty required field can match before the first edit. Use `:user-invalid` to delay feedback.
