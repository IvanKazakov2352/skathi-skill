# mod()

> Returns the modulus of two values, with the sign of the divisor.

Source: https://skathi.land/css/function-mod/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/mod

## Behavior

- Supported with constant arguments.

## Examples

### Loop a playhead within one beat

Set `--position` from script as the elapsed px; the playhead wraps every 48px.

```css
.playhead {
  position: absolute;
  left: mod(var(--position), 48px);
}
```

## Edge cases

- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
- Arguments in two units that only resolve per element, such as `1em` and `4px`, cannot be evaluated; in a size property the declaration is dropped with an advisory.
