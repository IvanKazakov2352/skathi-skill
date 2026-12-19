# @layer

> Declares cascade layers that control the order of precedence of groups of rules.

Source: https://skathi.land/css/at-layer/

- Kind: At-rule (At-rules)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@layer

## Behavior

- First appearance sets the order, including nested and anonymous layers. Unlayered styles win normal conflicts. Important declarations reverse layer order.

## Edge cases

- `@import "base.css" layer(base)` places the imported rules in the base layer. Importing the same file in another layer gives it that layer’s priority.

## Related

- [Tailwind CSS 4](feature-tailwind-4.md)
