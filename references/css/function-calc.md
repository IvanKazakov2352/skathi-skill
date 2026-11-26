# calc()

> Computes a value from an arithmetic expression, which can mix units.

Source: https://skathi.land/css/function-calc/

- Kind: Function (Values and units)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/calc

## Examples

### Fill the space under a fixed header

```css
.content {
  height: calc(100% - 48px);
  overflow-y: auto;
}
```

### Derive a radius scale from one token

```css
:root {
  --radius: 10px;
}
.card {
  border-radius: var(--radius);
}
.card .button {
  border-radius: calc(var(--radius) - 4px);
}
```

## Edge cases

- A `font-size` that computes below zero is clamped to `0`.
- Elsewhere, a `calc()` that cannot resolve drops its declaration as if it were invalid, with an advisory.

## Limitations

- Mixing `%` and a length works in sizes, `flex-basis`, insets, margins, padding, gaps and `border-radius`.
- In `translate()`, `translateX()` and `translateY()`, a `calc()` that mixes `%` or font-relative units with `px`, such as `calc(-100% - 8px)`, is skipped with an advisory while the other transform functions apply. Chain functions instead: `translateX(-100%) translateX(-8px)`.

## Related

- [min()](function-min.md)
- [max()](function-max.md)
- [clamp()](function-clamp.md)
