# max()

> Returns the largest of several values.

Source: https://skathi.land/css/function-max/

- Kind: Function (Values and units)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/max

## Behavior

- Width, height and their min/max bounds accept mixed percentages and lengths.

## Examples

### Keep a target clickable at small text sizes

```css
.icon-button {
  min-height: max(28px, 2.25em);
  min-width: max(28px, 2.25em);
}
```

## Edge cases

- `em`, `rem`, `ch` and viewport units mix freely, because each resolves to px before the comparison.
- A percentage in `max()` on `width` or `height` follows the corresponding dimension of the containing block.

## Related

- [min()](function-min.md)
- [clamp()](function-clamp.md)
- [calc()](function-calc.md)
