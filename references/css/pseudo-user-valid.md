# :user-valid

> Matches form fields that validate after the user has interacted with them.

Source: https://skathi.land/css/pseudo-user-valid/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:user-valid

## Examples

### Instead: confirm a field once the user has left it

```css
.field.touched:not(.invalid) {
  border-color: #3fb950;
}
```

## Edge cases

- A rule that uses it is dropped with an advisory; the other selectors of its list, as in `.a, .b:invalid`, still apply.
- In `querySelector()`, `querySelectorAll()` and `matches()` it matches nothing and logs an advisory; nothing is thrown.

## Instead

Key the style on an attribute or a class.
