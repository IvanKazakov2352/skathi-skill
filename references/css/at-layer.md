# @layer

> Declares cascade layers that control the order of precedence of groups of rules.

Source: https://skathi.land/css/at-layer/

- Kind: At-rule (At-rules)
- Status in Skathi: Planned
- Platforms: Windows: planned, macOS: planned, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/At-rules/@layer

## Behavior

- Tailwind's `@layer` is resolved by its build pass.

## Edge cases

- `@import "base.css" layer(base)` is inlined by `sk dev` and `sk build` without the layer, so those rules do apply, in source order.

## Limitations

- The rules inside are dropped for now.

## Related

- [Tailwind CSS 4](feature-tailwind-4.md)
