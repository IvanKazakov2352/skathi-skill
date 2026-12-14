# TouchEvent

> An event from a touch surface, with its list of touch points.

Source: https://skathi.land/web-platform/touch-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: not planned, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/TouchEvent

## Behavior

- On Windows and on Linux under Wayland a touch screen fires `touchstart`, `touchmove`, `touchend` and `touchcancel`, each after the finger's pointer event for the same change. There is no fixed limit on fingers at once.
- Each finger's events go to the element it went down on for its whole life, also once it moves off it. When that element leaves the document, they still go to it, and only its own listeners and those of its detached ancestors hear them, as in Chrome.
- `touches` lists every finger down, `targetTouches` those that started on the event's target, `changedTouches` the fingers that changed. Moves arrive once a frame: one `touchmove` per target, with every finger on it that moved. A `touchend` or `touchcancel` lists its finger only in `changedTouches`.
- `Touch.identifier` is the finger's `pointerId`. `clientX`/`clientY` and `pageX`/`pageY` are window CSS px (the window does not scroll), `screenX`/`screenY` add the window's position on screen.
- `radiusX` and `radiusY` are half the contact rectangle's width and height, `rotationAngle` the contact's orientation in `[0, 90)`, and `force` its pressure from 0 to 1, each where the touch screen reports it and `0` otherwise, as the spec has it. Under Wayland the radii are half the contact ellipse's axes and `force` is always `0`: `wl_touch` reports no pressure.
- `touchstart`, `touchmove` and `touchend` are cancelable when a listener on the path is not passive; `touchcancel` never is. Listeners for `touchstart` and `touchmove` on `window`, `document` and `<body>` are passive unless `{ passive: false }` says otherwise.
- `preventDefault()` on `touchstart`, `touchmove` or `touchend` keeps the tap's compatibility mouse events and `click` from firing.
- `preventDefault()` on `touchstart`, or on any `touchmove` before a pan or pinch has begun (the one that crosses 15 px included), keeps the host from panning, pinching or long-pressing for that touch; the finger's pointer events go on. A passive listener cannot. Once a pan or pinch has begun, its `touchmove`s and `touchend`s are no longer cancelable, and neither is the `touchstart` of a finger that joins it.
- A finger panning a scroll container scrolls it with the finger and flings it on lift, decelerating as gpui's touch scrolling does. Touching down anywhere in the window stops the fling, and that touch is no tap.
- Two fingers pinching fire `gesturestart`, `gesturechange` and `gestureend` and a Ctrl+`wheel`, as a trackpad pinch does, where `touch-action` allows `pinch-zoom`.
- `ontouchstart`, `ontouchmove`, `ontouchend` and `ontouchcancel` exist on elements, `document` and `window` only when a touch screen is present at startup (`navigator.maxTouchPoints` above 0), as in desktop Chrome and Firefox, so `'ontouchstart' in window` reads as on those browsers. `addEventListener` works either way. Constructible.

## Examples

### Test a swipe handler with synthesized touches

On Windows a touch screen fires the same events for real fingers.

```ts
export function simulateSwipe(card: HTMLElement, fromX: number, toX: number) {
  const touch = (x: number) => new Touch({ identifier: 1, target: card, clientX: x, clientY: 100 });
  card.dispatchEvent(new TouchEvent("touchstart", { touches: [touch(fromX)], bubbles: true }));
  card.dispatchEvent(new TouchEvent("touchmove", { touches: [touch(toX)], bubbles: true }));
  card.dispatchEvent(new TouchEvent("touchend", { changedTouches: [touch(toX)], bubbles: true }));
}
```

### Drag with one finger without a click afterwards

Cancelling touchstart keeps the tap's mouse events and click away.

```ts
knob.addEventListener("touchstart", (e) => e.preventDefault(), { passive: false });
knob.addEventListener("touchmove", (e) => {
  const finger = e.targetTouches[0];
  if (finger) knob.style.translate = `${finger.clientX}px 0`;
});
```

## Edge cases

- `new Touch()` without a `target` throws a `TypeError`.
- A `touches` entry that is not a `Touch` throws a `TypeError` from the `TouchEvent` constructor.

## Limitations

- `touchstart` fires after a text field has handled the press: it has taken focus and placed its caret, and cancelling `touchstart` does not undo that, unlike in Chrome. Elsewhere a cancelled `touchstart` keeps focus where it was, clears `:active`, and leaves a range input's thumb and a closed `<select>` as they were.
- A finger panning a `<textarea>` or `<sk-editor>` scrolls the page or container around it, not the field.
- macOS has no touch input: Macs have no touch screens, so no `TouchEvent` comes from the host there (see Touch hardware). On Linux it comes only under Wayland: X11 support is on its way out of Skathi, so X11 touch (XInput2) will not be built.
- `altitudeAngle`, `azimuthAngle` and `touchType` keep their defaults.

## Related

- [PointerEvent](pointer-event.md)
- [PointerEvent.pointerType](pointer-event-pointer-type.md)
- [navigator.maxTouchPoints](navigator-max-touch-points.md)
- [Touch hardware](touch-hardware.md)
- [VirtualKeyboard API](virtual-keyboard.md)
