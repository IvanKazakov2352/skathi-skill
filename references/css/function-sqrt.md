# sqrt()

> Returns the square root of a number.

Source: https://skathi.land/css/function-sqrt/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/sqrt

## Behavior

- Supported with constant arguments.

## Examples

### Size a bubble so its area tracks a count

```css
.bubble {
  width: calc(sqrt(var(--count)) * 6px);
  height: calc(sqrt(var(--count)) * 6px);
  border-radius: 50%;
}
```

## Edge cases

- `sqrt()` takes a plain number only; multiply the result by a unit, as above.
- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
