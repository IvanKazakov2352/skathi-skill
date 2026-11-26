# :default

> Matches the default option of a group of form controls.

Source: https://skathi.land/css/pseudo-default/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:default

## Examples

### Instead: label the default choice from a data attribute

```css
.choice[data-default] .choice-label::after {
  content: " (default)";
  color: #7d838c;
}
```

## Edge cases

- A rule that uses it is dropped with an advisory; the other selectors of its list, as in `.a, .b:invalid`, still apply.
- In `querySelector()`, `querySelectorAll()` and `matches()` it matches nothing and logs an advisory; nothing is thrown.

## Instead

Key the style on an attribute or a class.
