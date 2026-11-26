# Web Animations (`element.animate()`)

> Runs keyframe animations from script with `element.animate()`.

Source: https://skathi.land/css/feature-web-animations/

- Kind: Feature (Transitions and animations)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Element/animate

## Behavior

- Animates the same properties as `@keyframes`.

## Examples

### Shake a field when validation fails

```ts
function shake(field: HTMLElement) {
  field.animate(
    [
      { transform: "translateX(0px)" },
      { transform: "translateX(-6px)" },
      { transform: "translateX(6px)" },
      { transform: "translateX(0px)" },
    ],
    { duration: 240, easing: "ease-in-out" },
  );
}
```

### Fade a toast out, then remove it

If another part of the app calls `fade.cancel()`, `finished` rejects and the toast stays.

```ts
async function dismiss(toast: HTMLElement) {
  const fade = toast.animate({ opacity: [1, 0] }, { duration: 180, fill: "forwards" });
  try {
    await fade.finished;
  } catch {
    return;
  }
  toast.remove();
}
```

### Keep a panel's end position after the animation

`commitStyles()` writes the end value into the inline style, so cancelling the filling animation changes nothing on screen.

```ts
async function slideIn(panel: HTMLElement) {
  const slide = panel.animate(
    { transform: ["translateX(-240px)", "translateX(0px)"] },
    { duration: 200, easing: "ease-out", fill: "forwards" },
  );
  await slide.finished;
  slide.commitStyles();
  slide.cancel();
}
```

## Edge cases

- `cancel()` removes the effect at once and rejects `finished` with an `AbortError` `DOMException`; catch it wherever you await `finished`.
- `getAnimations()` lists only animations started from script; CSS animations and transitions have no `Animation` objects.
- `finished` settles, and `finish` fires, one frame after the frame that reaches the end; a filling animation paints its end value in between.
- Keyframes for a property Skathi does not interpolate, such as `filter`, give an advisory and change at the end; timing, promises and events still run.
- Reduced motion stops CSS transitions and animations but not `element.animate()`; check `matchMedia("(prefers-reduced-motion: reduce)")` before you start one.

## Related

- [@keyframes](at-keyframes.md)
- [animation](animation.md)
