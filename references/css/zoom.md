# zoom

> Scales an element and its descendants during layout.

Source: https://skathi.land/css/zoom/

- Kind: Property (Transforms)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/zoom

## Behavior

- Use a number or a percentage. Nested values multiply. The default is 1.
- A zoomed box takes up its scaled size. Use `transform: scale()` to leave the surrounding layout in place.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `1.5` | Supported | 0.2.0 |  |
| `125%` | Supported | 0.2.0 |  |

## Edge cases

- `getBoundingClientRect()` includes zoom. Computed lengths and `offsetWidth` stay in local CSS pixels.

## Related

- [transform](transform.md)
