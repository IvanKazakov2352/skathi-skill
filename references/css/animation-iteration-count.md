# animation-iteration-count

> Sets how many times an animation repeats.

Source: https://skathi.land/css/animation-iteration-count/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-iteration-count

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `1` | Supported | 0.2.0 |  |
| `infinite` | Supported | 0.2.0 |  |

## Examples

### Flash a row three times after it updates

```css
@keyframes flash {
  50% {
    background-color: #fef7e0;
  }
}
.row.updated {
  animation: flash 600ms ease-in-out 3;
}
```

## Edge cases

- A fractional count stops part-way through a cycle: `1.5` with `forwards` holds the point halfway through the keyframes.
- With `infinite`, `animationend` never fires.

## Related

- [animation](animation.md)
