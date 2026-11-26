# tan()

> Returns the tangent of an angle.

Source: https://skathi.land/css/function-tan/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/tan

## Behavior

- Supported with constant arguments.

## Examples

### Size the drop of a slanted ribbon

```css
.ribbon-fold {
  width: 48px;
  height: calc(tan(15deg) * 48px);
}
```

## Edge cases

- A plain number argument is taken as radians.
- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
