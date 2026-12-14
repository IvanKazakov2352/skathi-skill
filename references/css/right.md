# right

> Sets the offset of a positioned element from the right.

Source: https://skathi.land/css/right/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/right

## Behavior

- Including `calc()` with a percentage.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |

## Examples

### Place a close button in a dialog's corner

```css
.dialog {
  position: relative;
}
.dialog .close {
  position: absolute;
  top: 12px;
  right: 12px;
}
```

## Edge cases

- `initial` and `unset` reset the offset to `auto`.

## Related

- [inset](inset.md)
- [left](left.md)
- [position](position.md)
