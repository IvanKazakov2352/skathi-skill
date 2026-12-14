# inset

> Sets `top`, `right`, `bottom` and `left` in one declaration.

Source: https://skathi.land/css/inset/

- Kind: Shorthand (Layout)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/inset

## Behavior

- Including `calc()` with a percentage.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.2.0 |  |
| `0` | Supported | 0.2.0 |  |

## Examples

### Cover a window with a modal scrim

```css
.scrim {
  position: fixed;
  inset: 0;
  background: #00000080;
  z-index: 50;
}
```

### Stretch a drawer along one edge

```css
.drawer {
  position: absolute;
  inset: 0 0 0 auto;
  width: 320px;
}
```

## Edge cases

- `initial` and `unset` reset all four offsets to `auto`; a later longhand in the same block still applies on top.

## Related

- [top](top.md)
- [right](right.md)
- [bottom](bottom.md)
- [left](left.md)
- [inset-inline](inset-inline.md)
- [inset-block](inset-block.md)
