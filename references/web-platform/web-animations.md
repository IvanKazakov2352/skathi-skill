# Web Animations

> Animates elements from script with keyframes and timing, and controls running animations.

Source: https://skathi.land/web-platform/web-animations/

- Kind: API (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Element/animate

## Examples

### Shake a field that failed validation

```ts
export function shake(field: HTMLElement) {
  field.animate(
    [{ transform: "translateX(0)" }, { transform: "translateX(-6px)" }, { transform: "translateX(6px)" }, { transform: "translateX(0)" }],
    { duration: 240, iterations: 2, easing: "ease-in-out" },
  );
}
```

### Fade out a toast, then remove it

If something cancels the fade first, `finished` rejects with an `AbortError` and the toast stays.

```ts
export async function dismissToast(toast: HTMLElement) {
  const fade = toast.animate({ opacity: [1, 0] }, { duration: 200, fill: "forwards" });
  try {
    await fade.finished;
    toast.remove();
  } catch (e) {
    if ((e as DOMException).name !== "AbortError") throw e;
  }
}
```

### Keep a panel where its slide-in ended

`commitStyles()` writes the end value into the inline style, so cancelling the filling animation changes nothing on screen.

```ts
export async function slideOpen(panel: HTMLElement) {
  const slide = panel.animate(
    { transform: ["translateX(-100%)", "translateX(0)"] },
    { duration: 250, easing: "ease-out", fill: "forwards" },
  );
  await slide.finished;
  slide.commitStyles();
  slide.cancel();
}
```

## Edge cases

- `cancel()` removes the effect at once and rejects `finished` with an `AbortError`.
- `easing: "linear(...)"` throws a `TypeError`, and `CSS.supports("animation-timing-function", "linear(0, 1)")` is `false`.
- `animate` and `getAnimations` are on `HTMLElement.prototype` and `SVGElement.prototype`, not `Element.prototype`. `getAnimations()` lists script animations only, not CSS animations and transitions.
- `finish` and `finished` settle one frame after the frame that reached the end; a filling animation paints its end value meanwhile.
- Composite `add` and `accumulate`, pseudo-element targets and properties the animator cannot interpolate log an advisory; timing, promises and events still run.

## Related

- [ScrollTimeline](scroll-timeline.md)
- [ViewTimeline](view-timeline.md)
- [View Transitions](view-transitions.md)
