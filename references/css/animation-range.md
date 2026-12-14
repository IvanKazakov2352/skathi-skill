# animation-range

> Sets where on its timeline a scroll-driven animation starts and ends.

Source: https://skathi.land/css/animation-range/

- Kind: Shorthand (Transitions and animations)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-range

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- An `animation-range` declaration is dropped with an advisory, and `CSS.supports()` returns `false` for it.
- `element.animate()` with `rangeStart` or `rangeEnd` runs on `document.timeline`, with an advisory.

## Limitations

- Animations run on the document timeline.

## Related

- [animation-timeline](animation-timeline.md)
