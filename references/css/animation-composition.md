# animation-composition

> Sets how an animation's values combine with the underlying value and other animations.

Source: https://skathi.land/css/animation-composition/

- Kind: Property (Transitions and animations)
- Status in Skathi: Not planned
- Platforms: Windows: not planned, macOS: not planned, Linux: not planned
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-composition

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `add` | Unsupported |  | Not applied by the app stylesheet mapper. |

## Edge cases

- An `animation-composition` declaration is dropped with an advisory, and `CSS.supports()` returns `false` for it.
- In `element.animate()`, `composite: "add"` and `"accumulate"` give an advisory; the timing, promises and events still run.

## Related

- [animation](animation.md)
