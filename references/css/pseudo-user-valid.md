# :user-valid

> Matches form fields that validate after the user has interacted with them.

Source: https://skathi.land/css/pseudo-user-valid/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:user-valid

## Examples

### Confirm a completed field

```css
input:user-valid {
  border-color: #3fb950;
}
```

## Edge cases

- Assigning a value from script does not count as a user edit.
