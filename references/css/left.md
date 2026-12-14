# left

> Sets the offset of a positioned element from the left.

Source: https://skathi.land/css/left/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/left

## Behavior

- Including `calc()` with a percentage.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |

## Examples

### Center a tooltip over its trigger

```css
.tooltip {
  position: absolute;
  bottom: calc(100% + 6px);
  left: 50%;
  transform: translateX(-50%);
}
```

## Edge cases

- `initial` and `unset` reset the offset to `auto`.

## Related

- [inset](inset.md)
- [right](right.md)
- [position](position.md)
