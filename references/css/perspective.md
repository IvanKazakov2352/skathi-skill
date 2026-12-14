# perspective

> Sets the distance between the viewer and the z=0 plane, giving 3D-transformed children depth.

Source: https://skathi.land/css/perspective/

- Kind: Property (Transforms)
- Status in Skathi: Planned
- Platforms: Windows: planned, macOS: planned, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/perspective

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `100px` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- A declaration prints an advisory and changes nothing; `CSS.supports("perspective", "100px")` returns `false`.
- The `perspective()` function inside `transform` is dropped with an advisory, and the rest of the list still applies.

## Related

- [perspective-origin](perspective-origin.md)
- [transform-style](transform-style.md)
- [transform](transform.md)
