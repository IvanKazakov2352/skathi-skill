# cos()

> Returns the cosine of an angle.

Source: https://skathi.land/css/function-cos/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/cos

## Behavior

- Supported with constant arguments.

## Examples

### Orbit a dot around a center

```css
.orbit-dot {
  position: absolute;
  left: calc(50% + cos(var(--angle)) * 60px);
  top: calc(50% + sin(var(--angle)) * 60px);
}
```

## Edge cases

- A plain number argument is taken as radians.
- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
