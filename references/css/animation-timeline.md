# animation-timeline

> Drives an animation from a scroll or view timeline instead of time.

Source: https://skathi.land/css/animation-timeline/

- Kind: Property (Transitions and animations)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/animation-timeline

## Behavior

- Each frame draws the values of the scroll position it draws, for the wheel, a touchpad, the scrollbar, the keyboard and scripts.
- Animating `transform` or `opacity` this way costs no style or layout work, and a page at rest draws no frames.
- The `animation` shorthand resets it to `auto`, so declare it after the shorthand.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `auto, none` | Supported | 0.15.0 |  |
| `scroll()` | Supported | 0.15.0 | A scroll container's position: `root`, `nearest` or `self`, and an axis. |
| `view()` | Supported | 0.15.0 | The element's way through its scroll container: an axis, and one or two insets. |
| `--name` | Supported | 0.15.0 | A timeline another element names with `scroll-timeline` or `view-timeline`. |
| `auto` | Supported | 0.15.0 |  |
| `none` | Supported | 0.15.0 |  |
| `--a` | Supported | 0.15.0 |  |
| `scroll(root inline)` | Supported | 0.15.0 |  |
| `view(block 10% 20px)` | Supported | 0.15.0 |  |

## Examples

### Show how much of an article has been read

The bar is beside the scroll container, not inside it, so their common parent scopes the name.

```vue
<template>
  <div class="reader">
    <div class="progress" />
    <article class="article">
      <slot />
    </article>
  </div>
</template>

<style scoped>
@keyframes fill {
  from {
    transform: scaleX(0);
  }
  to {
    transform: scaleX(1);
  }
}
.reader {
  position: relative;
  height: 100%;
  timeline-scope: --article;
}
.article {
  height: 100%;
  overflow-y: auto;
  scroll-timeline: --article;
}
.progress {
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  height: 3px;
  background-color: #1a73e8;
  transform-origin: left;
  animation: fill linear;
  animation-timeline: --article;
}
</style>
```

### Reveal cards as they scroll into view

```css
@keyframes reveal {
  from {
    opacity: 0;
    transform: translateY(24px);
  }
}
.card {
  animation: reveal linear both;
  animation-timeline: view();
  animation-range: entry 10% cover 40%;
}
@media (prefers-reduced-motion: reduce) {
  .card {
    animation: none;
  }
}
```

## Edge cases

- The animation spans its `animation-range` whatever its duration and delay, split into its iterations. An infinite count holds the last keyframe.
- A container with nothing to scroll has an inactive timeline, and so do a hidden one and a name nobody declares. The animation then has no effect, whatever its fill mode.
- At the two ends of the timeline the first and last keyframes apply without a fill mode. An `animation-range` that ends earlier needs `both`, `forwards` or `backwards` to hold them.
- The visible area is the padding box less `scroll-padding`; insets in `view()` and `view-timeline-inset` replace the padding. Transforms do not move the subject on its timeline, `position: sticky` does.
- A paused animation keeps its progress while the box scrolls, and jumps to the scroll position when it resumes.
- `spring()` spreads its whole curve, settling included, over the range or the keyframe interval: there is no time to take a speed from, so it always ends on its keyframe.
- `animationstart` and `animationend` fire each time the scroll crosses the range, in either direction, with an `elapsedTime` of 0.
- An animation that changes the layout can move its own range. Skathi lays such a frame out twice at most and stops following after a few frames.
- With reduced motion on in the system settings, CSS animations do not run, these included.
- `element.animate()` takes a `ScrollTimeline` or a `ViewTimeline` for the same from script.

## Limitations

- A box with `overflow: hidden` does not scroll, so its timeline is inactive.

## Related

- [animation-range](animation-range.md)
- [scroll-timeline](scroll-timeline.md)
- [view-timeline](view-timeline.md)
- [timeline-scope](timeline-scope.md)
- [@keyframes](at-keyframes.md)
