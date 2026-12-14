# animation-timeline

> Drives an animation from a scroll or view timeline instead of time.

Source: https://skathi.land/css/animation-timeline/

- Kind: Property (Transitions and animations)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-timeline

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- An `animation-timeline` declaration is dropped with an advisory, and the animation runs on the document timeline.
- `element.animate()` with a `timeline` other than `document.timeline` runs on `document.timeline`, with an advisory.

## Limitations

- Animations run on the document timeline.

## Related

- [animation-range](animation-range.md)
