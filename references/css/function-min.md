# min()

> Returns the smallest of several values.

Source: https://skathi.land/css/function-min/

- Kind: Function (Values and units)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/min

## Behavior

- Width, height and their min/max bounds accept mixed percentages and lengths.

## Examples

### Cap a dialog's size and keep it inside the window

```css
.dialog {
  width: min(560px, 90vw);
  max-height: min(640px, 85vh);
}
```

## Edge cases

- `em`, `rem`, `ch` and viewport units mix freely, because each resolves to px before the comparison: `min(2em, 24px)` works.
- `width: min(200px, 100%)` uses the smaller of 200px and the available width of the containing block.

## Related

- [max()](function-max.md)
- [clamp()](function-clamp.md)
- [calc()](function-calc.md)
