# scroll-timeline

> Names a scroll container's position as a timeline for animations.

Source: https://skathi.land/css/scroll-timeline/

- Kind: Shorthand (Transitions and animations)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/scroll-timeline

## Behavior

- Takes a `--name` and an axis: `block` (the default), `inline`, `x` or `y`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.15.0 |  |
| `--a` | Supported | 0.15.0 |  |
| `--a x` | Supported | 0.15.0 |  |

## Examples

### Tie a sticky header's shadow to the list below it

```css
@keyframes lift {
  to {
    box-shadow: 0px 2px 8px rgb(0 0 0 / 0.2);
  }
}
.pane {
  timeline-scope: --messages;
}
.messages {
  overflow-y: auto;
  scroll-timeline: --messages;
}
.pane-header {
  animation: lift linear both;
  animation-timeline: --messages;
  animation-range: 0px 24px;
}
```

## Edge cases

- The name is looked up on the animated element, then on its ancestors. When several boxes under a `timeline-scope` declare it, the last one in the document answers.
- On one element a scroll timeline wins over a view timeline of the same name, and a later name over an earlier one.

## Related

- [animation-timeline](animation-timeline.md)
- [view-timeline](view-timeline.md)
- [timeline-scope](timeline-scope.md)
