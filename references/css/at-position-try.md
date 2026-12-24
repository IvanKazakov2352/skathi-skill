# @position-try

> Describes another position for an anchored element, for `position-try-fallbacks`.

Source: https://skathi.land/css/at-position-try/

- Kind: At-rule (At-rules)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@position-try

## Behavior

- Sets insets, margins, sizes, `align-self`, `justify-self`, `position-anchor` and `position-area`. Other properties and `!important` are dropped, with an advisory.
- `var()` reads the variables of the element that uses the rule.
- When several rules have the name, the last one in the strongest layer applies, as with `@keyframes`.

## Related

- [position-try-fallbacks](position-try-fallbacks.md)
- [position-try-order](position-try-order.md)
- [position-area](position-area.md)
