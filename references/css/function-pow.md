# pow()

> Raises a number to a power.

Source: https://skathi.land/css/function-pow/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/pow

## Behavior

- Supported with constant arguments.

## Examples

### Build a modular type scale

```css
.heading {
  font-size: calc(1rem * pow(1.25, var(--step)));
}
.heading.h1 {
  --step: 4;
}
.heading.h2 {
  --step: 3;
}
```

## Edge cases

- `pow()` takes plain numbers only; multiply the result by a unit, as above.
- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
