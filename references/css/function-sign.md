# sign()

> Returns -1, 0 or 1 depending on the sign of its argument.

Source: https://skathi.land/css/function-sign/

- Kind: Function (Values and units)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/sign

## Behavior

- Supported with constant arguments.

## Examples

### Point a trend arrow up or down

For an arrow drawn pointing right and `--change` set to the day's change, a gain turns it up and a loss turns it down.

```css
.trend-arrow {
  transform: rotate(calc(sign(var(--change)) * -90deg));
  transition: transform 200ms ease;
}
```

## Edge cases

- `var()` arguments count as constant: they are substituted before the function is evaluated, so the function can take a value set from script.
