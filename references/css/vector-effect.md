# vector-effect

> Sets how an SVG element's stroke reacts to transforms.

Source: https://skathi.land/css/vector-effect/

- Kind: Property (SVG properties in CSS)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/vector-effect

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `non-scaling-stroke` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- In an app stylesheet, `vector-effect` has no effect and `sk dev` prints an advisory. `CSS.supports("vector-effect", "non-scaling-stroke")` returns `false`.

## Limitations

- The stroke scales with the shape even when `non-scaling-stroke` is set as an SVG attribute.
