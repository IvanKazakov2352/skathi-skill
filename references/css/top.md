# top

> Sets the offset of a positioned element from the top.

Source: https://skathi.land/css/top/

- Kind: Property (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/top

## Behavior

- Including `calc()` with a percentage.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `10px` | Supported | 0.2.0 |  |

## Examples

### Drop a menu just under its trigger

```css
.menu-anchor {
  position: relative;
}
.menu {
  position: absolute;
  top: calc(100% + 4px);
  left: 0;
}
```

## Edge cases

- `initial` and `unset` reset the offset to `auto`.

## Related

- [inset](inset.md)
- [bottom](bottom.md)
- [position](position.md)
