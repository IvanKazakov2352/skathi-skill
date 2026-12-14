# scroll-margin

> Sets the outset of an element's snap and scroll-into-view area.

Source: https://skathi.land/css/scroll-margin/

- Kind: Shorthand (Scrolling)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scroll-margin

## Behavior

- Grows the box snap positions and `scrollIntoView()` align.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `0` | Supported | 0.4.0 |  |
| `10px` | Supported | 0.4.0 |  |

## Edge cases

- It takes a length; `auto` and percentages are invalid and the declaration is dropped with an advisory, as in browsers.
- `scroll-margin-inline` sets left and right, `scroll-margin-block` top and bottom.

## Related

- [scroll-padding](scroll-padding.md)
- [scroll-snap-align](scroll-snap-align.md)
