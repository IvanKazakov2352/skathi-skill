# scroll-padding

> Sets the inset of a scroll container's snap and scroll-into-view area.

Source: https://skathi.land/css/scroll-padding/

- Kind: Shorthand (Scrolling)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scroll-padding

## Behavior

- Shrinks the area snap positions and `scrollIntoView()` align to. `auto` is 0.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto` | Supported | 0.4.0 |  |
| `10px` | Supported | 0.4.0 |  |
| `10%` | Supported | 0.4.0 |  |

## Examples

### Keep snapped and scrolled-to rows clear of a sticky header

```css
.list {
  overflow-y: auto;
  scroll-padding-top: 48px;
}
```

## Edge cases

- A percentage is of the scroll container's own size on that axis.
- `scroll-padding-inline` sets left and right, `scroll-padding-block` top and bottom.

## Related

- [scroll-margin](scroll-margin.md)
- [scroll-snap-type](scroll-snap-type.md)
