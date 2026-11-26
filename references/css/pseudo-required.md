# :required

> Matches form fields that are required.

Source: https://skathi.land/css/pseudo-required/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:required

## Examples

### Instead: mark required fields by their attribute

```css
.field[required] {
  border-left: 2px solid #ff5c5c;
}
```

## Edge cases

- A rule that uses it is dropped with an advisory; the other selectors of its list, as in `.a, .b:invalid`, still apply.
- In `querySelector()`, `querySelectorAll()` and `matches()` it matches nothing and logs an advisory; nothing is thrown.

## Instead

Key the style on an attribute or a class.
