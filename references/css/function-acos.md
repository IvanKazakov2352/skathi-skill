# acos()

> Returns the arccosine of a number, as an angle.

Source: https://skathi.land/css/function-acos/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/acos

## Behavior

- Supported with constant arguments.

## Examples

### Open a hinge from a ratio

`--closed: 1` gives `0deg`, a shut lid; `0` gives `90deg`.

```css
.lid {
  transform-origin: left;
  transform: rotate(acos(var(--closed)));
}
```

## Edge cases

- An argument outside -1 to 1, such as `acos(2)`, has no angle and makes the declaration invalid.
- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
