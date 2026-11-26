# hypot()

> Returns the square root of the sum of the squares of its arguments.

Source: https://skathi.land/css/function-hypot/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/hypot

## Behavior

- Supported with constant arguments.

## Examples

### Size a ripple to reach the farthest corner

```css
.card {
  --card-w: 320px;
  --card-h: 180px;
}
.card .ripple {
  width: calc(2 * hypot(var(--card-w), var(--card-h)));
  height: calc(2 * hypot(var(--card-w), var(--card-h)));
  border-radius: 50%;
}
```

## Edge cases

- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
- Arguments in two units that only resolve per element, such as `1em` and `4px`, cannot be evaluated; in a size property the declaration is dropped with an advisory.
