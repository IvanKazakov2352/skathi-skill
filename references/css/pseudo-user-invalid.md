# :user-invalid

> Matches form fields that do not validate after the user has interacted with them.

Source: https://skathi.land/css/pseudo-user-invalid/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:user-invalid

## Examples

### Show the hint after an unsuccessful edit

```css
input:user-invalid + .hint {
  color: #ff5c5c;
}
```

## Edge cases

- A text field starts matching after an edit and blur, or after an attempted submission.
