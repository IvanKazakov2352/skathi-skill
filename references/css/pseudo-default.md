# :default

> Matches the default submit button, initially checked controls and initially selected options.

Source: https://skathi.land/css/pseudo-default/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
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

- A rule that uses it is dropped with an advisory; the other selectors of its list, as in `.a, .b:modal`, still apply.
- In `querySelector()`, `querySelectorAll()` and `matches()` it matches nothing and logs an advisory; nothing is thrown.
