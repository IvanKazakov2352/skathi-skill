# backface-visibility

> Sets whether the back face of an element is visible when it is turned away from the viewer.

Source: https://skathi.land/css/backface-visibility/

- Kind: Property (Transforms)
- Status in Skathi: Planned
- Platforms: Windows: planned, macOS: planned, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/backface-visibility

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `hidden` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- A declaration prints an advisory and changes nothing; `CSS.supports("backface-visibility", "hidden")` returns `false`.

## Related

- [transform-style](transform-style.md)
