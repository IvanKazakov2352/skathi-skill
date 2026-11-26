# clamp()

> Clamps a value between a minimum and a maximum.

Source: https://skathi.land/css/function-clamp/

- Kind: Function (Values and units)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Values/clamp

## Behavior

- Width, height and their min/max bounds accept mixed percentages and lengths.

## Examples

### Scale a title with the window, within bounds

```css
.page-title {
  font-size: clamp(18px, 1.5vw + 10px, 30px);
  line-height: 1.2;
}
```

## Edge cases

- If the minimum is larger than the maximum, the minimum wins.
- `height: clamp(12px, 50%, 60px)` uses half the containing block's height between the two limits.

## Related

- [min()](function-min.md)
- [max()](function-max.md)
- [calc()](function-calc.md)
