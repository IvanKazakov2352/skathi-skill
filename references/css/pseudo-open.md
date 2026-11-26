# :open

> Matches elements in an open state, such as an open `<details>` or `<dialog>`.

Source: https://skathi.land/css/pseudo-open/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:open

## Edge cases

- A rule that uses it is dropped with an advisory; the other selectors of its list, as in `.a, .b:invalid`, still apply.
- In `querySelector()`, `querySelectorAll()` and `matches()` it matches nothing and logs an advisory; nothing is thrown.
