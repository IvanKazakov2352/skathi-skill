# Touch hardware

> What capacitive screens, infrared and optical frames, resistive panels and pen digitizers report, and what a page reads when they leave something out.

Source: https://skathi.land/web-platform/touch-hardware/

- Kind: Feature (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: not planned, Linux: partial

## Behavior

- Touch hardware differs in what it measures. A capacitive screen usually reports ten contacts, each with a contact box and often pressure. An infrared or optical frame around a large display reports fewer (often two to six, some twenty or more), with a large contact box or none, and no pressure. A resistive panel reports one contact and rarely more than its position. Skathi passes on what the device reports and never fills in what it leaves out; the defaults below are the ones the Pointer Events and Touch Events specs give.
- Contacts: `navigator.maxTouchPoints` is the most contacts the touch screens report at once. On Windows it is `SM_MAXIMUMTOUCHES`, the largest number of contacts any digitizer reports (pens included), and `0` unless a touch digitizer is ready, so a pen tablet alone reads `0`, as in Chrome. It is read once and again after Windows reports a device or settings change. Under Wayland it is `10` while the seat has touch and `0` without, because no Wayland protocol says how many contacts a screen tracks. Every contact the system delivers reaches the page: there is no limit of ten anywhere.
- `width` and `height`: the contact box in CSS px where the device reports one, `1` where it does not. On Windows that is the touch mask's contact area; an empty box, Windows' default for a device without one and what devices send on lift, counts as none. Under Wayland it is the `wl_touch.shape` ellipse's minor and major axes. `Touch.radiusX` and `radiusY` are half of them, or `0`.
- `pressure`: on Windows, the touch mask's pressure, 0 to 1024 scaled to 0 to 1, where the device reports it, `0` on `pointerup`. A device that reports `0` while touching reads `0`. Without pressure (most frames and resistive panels, and Wayland, whose `wl_touch` has none) a finger reads `0.5` while down and `0` otherwise. `Touch.force` is the same pressure, or `0` without one.
- `Touch.rotationAngle`: the contact's orientation where the device reports one, in `[0, 90)` with the radii swapped past a quarter turn, `0` otherwise. On Windows it is `POINTER_TOUCH_INFO`'s orientation taken modulo 180, as Chrome does, applied to the contact box; under Wayland the `wl_touch.orientation`.
- `tiltX`, `tiltY`, `twist` and `tangentialPressure` are `0` for a finger: no touch screen reports them through Windows or Wayland. `altitudeAngle`, `azimuthAngle` and `touchType` keep their defaults.
- Hover: some pen-and-touch digitizers sense a finger above the glass. The web has no hovering finger, so such a finger fires nothing until it touches, and its hovering can never start a contact or leave one down, as in Chrome. `(hover: hover)` and `(any-hover: hover)` follow the mouse, not the touch screen; see the `pointer` media feature for Windows tablets.
- Ghost contacts: an older frame may report a contact for a frame or two, or one that jumps. They are delivered as reported; Skathi does not filter them, since a filter would also drop real taps. A contact that ends without a proper lift still ends for the page. It ends with `pointercancel` and `touchcancel` when Windows cancels it (a rejected palm, a device removed while touched), when another window captures it, when its id goes down again before its lift came, when the Wayland seat loses its touch capability, and on `wl_touch.cancel`. It ends with `pointerup` and `touchend` when Windows reports it no longer in contact without the lift message, or delivers the lift of a pointer it can no longer describe.
- Palm rejection is the device's and the system's: Windows may cancel a contact the device marked as possibly accidental, and the page then sees `pointercancel`. Skathi does not read `POINTER_FLAG_CONFIDENCE` itself: a device that rejects accidental touches on its own need not report confidence, so its absence does not mean a palm.
- Feature-detect rather than assume a phone screen: read `navigator.maxTouchPoints` before relying on two-finger gestures and keep a one-finger way to do the same; treat `width` and `height` of `1` as no contact size; do not scale strokes by `pressure` on touch unless it varies; and use `(any-pointer: coarse)` for hit-target sizes.
- macOS: Macs have no touch screens, and Skathi reports none. `navigator.maxTouchPoints` is `0`, `'ontouchstart' in window` is false, no pointer is `"touch"` and no `TouchEvent` comes from the host. The trackpad is the mouse: two-finger scrolling is `wheel` with pixel deltas, momentum included; a pinch is `gesturestart`, `gesturechange` and `gestureend` with a Ctrl+`wheel`; a Force Touch press changes the mouse's `pressure`; rotation and smart zoom fire nothing. A tablet pen, and an Apple Pencil through Sidecar where macOS delivers it as tablet events, is `"pen"` with pressure and tilt. A third-party touch display's driver gives macOS mouse input, so it arrives as the mouse. `(pointer: fine)`, `(any-pointer: fine)`, `(hover: hover)` and `(any-hover: hover)` match, `coarse` never does. `touch-action` changes nothing there: it applies only to fingers on a touch screen, never to the trackpad or the wheel, as in browsers. `navigator.virtualKeyboard` exists and does nothing.
- For code that works on all three platforms: press and drag with pointer events, which cover the mouse, a pen and a finger alike, rather than touch events; take zoom from Ctrl+`wheel` or the `gesture*` events, which a trackpad pinch fires on every platform and two fingers fire on a touch screen; leave scrolling to the host or read `wheel`; and treat touch as an extra, detected with `navigator.maxTouchPoints` or `(any-pointer: coarse)`, never as a requirement.
- To report a device's behaviour, run the app with `GPUI_TOUCH_TRACE` set to a file path: each process appends every touch message it receives (Windows `WM_POINTER` or Wayland `wl_touch`) as text to that path with its process id added, so `touch.trace` becomes `touch-1234.trace`. It is off unless set.

## Examples

### Read only what the screen reports

An infrared frame or a resistive panel reports no pressure and may report no contact size or only one contact.

```ts
const multiTouch = navigator.maxTouchPoints > 1;
let pressures = new Set<number>();

canvas.addEventListener("pointerdown", () => (pressures = new Set()));
canvas.addEventListener("pointermove", (e) => {
  if (e.pointerType !== "touch" || !e.buttons) return;
  pressures.add(e.pressure);
  // A screen without pressure reads 0.5 throughout; only a varying value is a measurement.
  const width = pressures.size > 1 ? 2 + 8 * e.pressure : 4;
  // 1 × 1 is "no contact size", not a one-pixel finger.
  const blob = e.width > 1 || e.height > 1 ? Math.max(e.width, e.height) : width;
  draw(e.clientX, e.clientY, blob);
});

zoomButtons.hidden = multiTouch; // a single-touch panel cannot pinch
```

### Pan and zoom the same way on every platform

Pointer events cover the mouse, a pen and a finger; a trackpad pinch and a two-finger pinch both arrive as Ctrl+wheel, so this runs unchanged on a Mac, which has no touch. Give the view `touch-action: pinch-zoom` so one finger drags it instead of scrolling the page and two still pinch.

```ts
let scale = 1;

view.addEventListener("pointerdown", (e) => view.setPointerCapture(e.pointerId));
view.addEventListener("pointermove", (e) => {
  if (e.buttons && e.isPrimary) panBy(e.movementX, e.movementY);
});
view.addEventListener(
  "wheel",
  (e) => {
    if (!e.ctrlKey) return;
    e.preventDefault();
    scale = Math.min(8, Math.max(0.25, scale * Math.exp(-e.deltaY / 100)));
  },
  { passive: false },
);
```

## Limitations

- No touch input on macOS. Raw trackpad contacts (`NSTouch`) are positions on the trackpad, not on the window, and no browser exposes them as touches, so they are not delivered. On Linux touch comes only under Wayland.

## Related

- [TouchEvent](touch-event.md)
- [PointerEvent.pointerType](pointer-event-pointer-type.md)
- [PointerEvent.pressure](pointer-event-pressure.md)
- [navigator.maxTouchPoints](navigator-max-touch-points.md)
