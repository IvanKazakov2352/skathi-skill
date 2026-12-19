# :read-only

> Matches elements the user cannot edit.

Source: https://skathi.land/css/pseudo-read-only/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:read-only

## Examples

### Instead: style read-only fields by their attribute

```css
.field[readonly] {
  border-color: transparent;
  background-color: transparent;
}
```

## Edge cases

- A rule that uses it is dropped with an advisory; the other selectors of its list, as in `.a, .b:modal`, still apply.
- In `querySelector()`, `querySelectorAll()` and `matches()` it matches nothing and logs an advisory; nothing is thrown.
