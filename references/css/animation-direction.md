# animation-direction

> Sets whether an animation runs forwards, backwards or alternates.

Source: https://skathi.land/css/animation-direction/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-direction

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.2.0 |  |
| `alternate` | Supported | 0.2.0 |  |

## Examples

### Breathe a recording indicator in and out

`alternate` plays every second cycle backwards, so the dot fades out as smoothly as it fades in.

```css
@keyframes breathe {
  from {
    opacity: 0.4;
  }
  to {
    opacity: 1;
  }
}
.rec-dot {
  animation: breathe 1.2s ease-in-out infinite alternate;
}
```

## Edge cases

- With `alternate` and an even iteration count, the animation ends on its `from` keyframe, and `forwards` holds that value.
- With `reverse`, a `backwards` fill shows the `to` keyframe during the delay.

## Related

- [animation](animation.md)
