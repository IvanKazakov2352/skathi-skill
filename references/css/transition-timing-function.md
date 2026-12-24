# transition-timing-function

> Sets the easing curve of a transition.

Source: https://skathi.land/css/transition-timing-function/

- Kind: Property (Transitions and animations)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/transition-timing-function

## Behavior

- `linear()` easing is not parsed.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `ease` | Supported | 0.2.0 |  |
| `linear` | Supported | 0.2.0 |  |
| `spring(1 170 26)` | Supported | 0.2.0 |  |
| `linear(0, 1)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |
| `spring(1 170)` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Pop a badge in with an overshoot

The curve's second control point is above 1, so the badge grows past full size and settles back.

```css
.badge {
  transform: scale(0);
  opacity: 0;
  transition: transform 300ms cubic-bezier(0.34, 1.56, 0.64, 1), opacity 150ms linear;
}
.badge.shown {
  transform: scale(1);
  opacity: 1;
}
```

## Edge cases

- An easing that overshoots carries `transform` and lengths past their end value and back, while `opacity` and colour channels are clamped to their valid range.
- `cubic-bezier()` x values outside 0 to 1 are clamped into that range, with an advisory.

## Related

- [transition](transition.md)
- [Easing functions](easing-functions.md)
