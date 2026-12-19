# :in-range

> Matches a control whose value satisfies its range limits.

Source: https://skathi.land/css/pseudo-in-range/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:in-range

## Examples

### Highlight an allowed amount

```css
input:in-range {
  border-color: #3fb950;
}
```

## Edge cases

- A step mismatch can make an in-range value invalid.
