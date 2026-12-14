# scroll-snap-align

> Sets the snap position of an element inside a snapping scroll container.

Source: https://skathi.land/css/scroll-snap-align/

- Kind: Property (Scrolling)
- Status in Skathi: Supported since 0.4.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scroll-snap-align

## Behavior

- The two-value form is block (y) then inline (x).

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none, start, end, center` | Supported | 0.4.0 |  |
| `start` | Supported | 0.4.0 |  |
| `none` | Supported | 0.4.0 |  |
| `start end` | Supported | 0.4.0 |  |

## Edge cases

- A snap position that falls outside the scroll range is clamped to it, so the first and last elements still snap with `center` or `end`.
- `scrollIntoView()` on an element that is a snap area lands on that element's snap position, whatever `block` and `inline` ask for.

## Related

- [scroll-snap-type](scroll-snap-type.md)
- [scroll-snap-stop](scroll-snap-stop.md)
