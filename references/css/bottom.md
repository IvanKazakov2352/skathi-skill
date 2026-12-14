# bottom

> Sets the offset of a positioned element from the bottom.

Source: https://skathi.land/css/bottom/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/bottom

## Behavior

- Including `calc()` with a percentage.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |

## Examples

### Keep a jump-to-latest button above the composer

```css
.thread {
  position: relative;
}
.jump-to-latest {
  position: absolute;
  bottom: 72px;
  right: 16px;
}
```

## Edge cases

- `initial` and `unset` reset the offset to `auto`.

## Related

- [inset](inset.md)
- [top](top.md)
- [position](position.md)
