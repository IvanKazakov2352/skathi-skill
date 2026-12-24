# ViewTimeline

> Runs an animation from an element's way through its scroll container.

Source: https://skathi.land/web-platform/view-timeline/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.15.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.15: Arrived in 0.15.0.
- MDN: https://developer.mozilla.org/docs/Web/API/ViewTimeline

## Behavior

- Takes a `subject`, an `axis`, and an `inset` as CSS text or an array of `CSS.px()` and `CSS.percent()`.
- `rangeStart` and `rangeEnd` of `element.animate()` take the names `cover`, `contain`, `entry`, `exit`, `entry-crossing`, `exit-crossing` and `scroll`.

## Examples

### Fade a card in as it enters

```ts
export function revealOnEntry(card: HTMLElement) {
  return card.animate(
    { opacity: [0, 1], transform: ["translateY(24px)", "none"] },
    { timeline: new ViewTimeline({ subject: card }), rangeStart: "entry 10%", rangeEnd: "cover 40%", fill: "both" },
  );
}
```

## Edge cases

- The scroll container is the nearest one around the subject and follows it when it moves to another place in the page.
- `startOffset` and `endOffset` are the scroll positions where the subject comes into view and has left it, or `null` while there is nothing to scroll.
- Without an `inset` the visible area is the padding box less `scroll-padding`.

## Limitations

- The `offset` of a keyframe takes a number, not a range name such as `entry 0%`.

## Related

- [ScrollTimeline](scroll-timeline.md)
- [Web Animations](web-animations.md)
- [IntersectionObserver](intersection-observer.md)
