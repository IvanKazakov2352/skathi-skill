# animation-timing-function

> Sets the easing curve of an animation.

Source: https://skathi.land/css/animation-timing-function/

- Kind: Property (Transitions and animations)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-timing-function

## Behavior

- `linear()` easing is not parsed.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `ease` | Supported | 0.2.0 |  |
| `cubic-bezier(0.34, 1.56, 0.64, 1)` | Supported | 0.2.0 |  |
| `spring(0.3)` | Supported | 0.2.0 |  |
| `spring(1)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Ease each leg of a bounce separately

Each keyframe's easing shapes the segment from it to the next keyframe that sets the same property.

```css
@keyframes drop {
  0% {
    transform: translateY(-40px);
    animation-timing-function: ease-in;
  }
  60% {
    transform: translateY(0px);
    animation-timing-function: ease-out;
  }
  80% {
    transform: translateY(-8px);
    animation-timing-function: ease-in;
  }
  100% {
    transform: translateY(0px);
  }
}
.badge {
  animation: drop 600ms both;
}
```

## Edge cases

- The easing shapes each segment between two keyframes, not the whole cycle: with `ease` and keyframes at `0%`, `50%` and `100%`, the value eases in and out twice per cycle.
- Inside `@keyframes`, `animation-timing-function` applies to the segment that starts at that keyframe; a keyframe without one uses the element's `animation-timing-function`.

## Related

- [animation](animation.md)
- [Easing functions](easing-functions.md)
