# :out-of-range

> Matches a control whose value falls outside its range limits.

Source: https://skathi.land/css/pseudo-out-of-range/

- Kind: Pseudo-class (Selectors)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Selectors/:out-of-range

## Examples

### Mark a value outside its limits

```css
input:out-of-range {
  border-color: #ff5c5c;
}
```

## Edge cases

- A time range can wrap past midnight when `min` is later than `max`.
