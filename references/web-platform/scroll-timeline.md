# ScrollTimeline

> Runs an animation from the position of a scroll container instead of time.

Source: https://skathi.land/web-platform/scroll-timeline/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/API/ScrollTimeline

## Behavior

- Takes a `source`, the page by default, and an `axis`: `block`, `inline`, `x` or `y`.
- Pass it as the `timeline` of `element.animate()`, with `rangeStart` and `rangeEnd` for a part of the scroll.
- Each frame draws the values of the scroll position it draws, without running a script.

## Examples

### Show how far an article has been read

```ts
export function trackReading(article: HTMLElement, bar: HTMLElement) {
  return bar.animate(
    { transform: ["scaleX(0)", "scaleX(1)"] },
    { timeline: new ScrollTimeline({ source: article }) },
  );
}
```

## Edge cases

- Times are percentages: `currentTime` reads as `CSS.percent(50)` half way, and setting it to a number throws a `TypeError`.
- The animation spans its range whatever its `duration`. With a `duration`, `delay` and `endDelay` take their share of the range.
- `play()` ties the start to the range. While there is nothing to scroll, `ready` waits and the animation has no effect.
- `finished` resolves when the scroll reaches the end of the range. Scrolling back plays the animation again, with a new `finished` promise.
- The animation lives as long as its element or until `cancel()`, and a finished one is never replaced by a later one.

## Limitations

- A box with `overflow: hidden` does not scroll, so its timeline is inactive.

## Related

- [ViewTimeline](view-timeline.md)
- [Web Animations](web-animations.md)
