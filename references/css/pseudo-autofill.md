# :autofill

> Matches an input whose value the browser has autofilled.

Source: https://skathi.land/css/pseudo-autofill/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:autofill

## Examples

### Instead: tint fields your app filled from a saved profile

```css
.field[data-prefilled] {
  background-color: #1f2a3a;
}
```

## Edge cases

- A rule that uses it is dropped with an advisory; the other selectors of its list, as in `.a, .b:invalid`, still apply.
- In `querySelector()`, `querySelectorAll()` and `matches()` it matches nothing and logs an advisory; nothing is thrown.

## Instead

Key the style on an attribute or a class.
