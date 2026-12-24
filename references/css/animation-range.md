# animation-range

> Sets where on its timeline a scroll-driven animation starts and ends.

Source: https://skathi.land/css/animation-range/

- Kind: Shorthand (Transitions and animations)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-range

## Behavior

- `@keyframes` selectors take the same names, as in `entry 0%`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `normal` | Supported | 0.15.0 |  |
| `lengths and percentages` | Supported | 0.15.0 | Measured from the start of the timeline. |
| `cover, contain, entry, exit, entry-crossing, exit-crossing, scroll` | Supported | 0.15.0 | A part of a view timeline. |
| `entry` | Supported | 0.15.0 |  |
| `entry 25% cover 50%` | Supported | 0.15.0 |  |
| `10px 90%` | Supported | 0.15.0 |  |

## Examples

### Fade a card in as it enters and out as it leaves

```css
@keyframes in-and-out {
  entry 0% {
    opacity: 0;
  }
  entry 100% {
    opacity: 1;
  }
  exit 0% {
    opacity: 1;
  }
  exit 100% {
    opacity: 0;
  }
}
.card {
  animation: in-and-out linear both;
  animation-timeline: view();
}
```

### Shrink a header over the first 120 pixels

```css
@keyframes shrink {
  to {
    transform: scale(0.8);
  }
}
.header {
  animation: shrink linear both;
  animation-timeline: scroll(root);
  animation-range: 0px 120px;
}
```

## Edge cases

- `entry` alone is `entry 0% entry 100%`; `entry exit` is `entry 0% exit 100%`.
- `entry` runs from the first pixel in view until the element is fully in view, or fills the visible area when it is taller. `entry-crossing` always runs until its end edge is in.
- On a `scroll()` timeline, which has no such parts, a name stands for the whole scroll, and keyframes with a name are left out.
- `element.animate()` takes `rangeStart` and `rangeEnd`. The keyframes of a script have no range names in their `offset`.

## Related

- [animation-timeline](animation-timeline.md)
- [@keyframes](at-keyframes.md)
