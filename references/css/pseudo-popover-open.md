# :popover-open

> Accepted in selectors and never matches.

Source: https://skathi.land/css/pseudo-popover-open/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:popover-open

## Edge cases

- A rule that uses it is dropped with an advisory; the other selectors of its list, as in `.a, .b:modal`, still apply.
- In `querySelector()`, `querySelectorAll()` and `matches()` it matches nothing and logs an advisory; nothing is thrown.
