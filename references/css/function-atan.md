# atan()

> Returns the arctangent of a number, as an angle.

Source: https://skathi.land/css/function-atan/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/atan

## Behavior

- Supported with constant arguments.

## Examples

### Tilt a trend line to its slope

```css
.trend-line {
  transform-origin: left;
  transform: rotate(atan(var(--slope)));
}
```

## Edge cases

- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
