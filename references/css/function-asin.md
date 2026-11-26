# asin()

> Returns the arcsine of a number, as an angle.

Source: https://skathi.land/css/function-asin/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/asin

## Behavior

- Supported with constant arguments.

## Examples

### Turn a gauge needle from a level

`--level` runs from -1 to 1 and the needle sweeps from -90deg to 90deg.

```css
.gauge-needle {
  transform-origin: bottom;
  transform: rotate(asin(var(--level)));
}
```

## Edge cases

- An argument outside -1 to 1, such as `asin(2)`, has no angle and makes the declaration invalid.
- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
