# animation-duration

> Sets how long one cycle of an animation takes.

Source: https://skathi.land/css/animation-duration/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-duration

## Behavior

- On a scroll or view timeline an animation spans its `animation-range`, whatever its duration.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `1s` | Supported | 0.2.0 |  |
| `auto` | Supported | 0.2.0 |  |

## Examples

### Run one keyframes block at two speeds

```css
@keyframes bounce {
  to {
    transform: translateY(-4px);
  }
}
.typing-dot {
  animation: bounce 400ms ease-in-out infinite alternate;
}
.typing-dot.idle {
  animation-duration: 1200ms;
}
```

## Edge cases

- Changing the duration of a running animation keeps its start time, so it jumps to the point that the elapsed time reaches under the new duration.
- A lone `animation-duration` in another rule or an inline style changes the animation already declared instead of replacing the list.

## Related

- [animation](animation.md)
