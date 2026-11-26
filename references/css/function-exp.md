# exp()

> Returns e raised to the power of a number.

Source: https://skathi.land/css/function-exp/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/exp

## Behavior

- Supported with constant arguments.

## Examples

### Turn a zoom slider into a scale factor

With `--zoom` from -1 to 1, each step of the slider multiplies the size by the same factor.

```css
.canvas-content {
  transform-origin: top left;
  transform: scale(exp(var(--zoom)));
}
```

## Edge cases

- `exp()` takes a plain number only.
- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
