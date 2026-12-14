# PointerEvent.pointerType

> The kind of device behind the event: `"mouse"`, `"pen"` or `"touch"`.

Source: https://skathi.land/web-platform/pointer-event-pointer-type/

- Kind: Property (DOM and events)
- Status in Skathi: Partial since 0.5.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/PointerEvent/pointerType

## Syntax

```ts
readonly PointerEvent.pointerType: string
```

## Behavior

- A stylus reports `"pen"` with `pointerId` `2`, the mouse `"mouse"` with `1`. Each is the primary pointer of its type.
- A pen hovering in range fires `pointerover`, `pointerenter` and `pointermove` with `buttons` `0`; leaving range fires `pointerout` and `pointerleave`.
- The compatibility mouse events follow a pen's pointer events, unless `pointerdown` called `preventDefault()`; then the stroke's `mousedown`, `mousemove` and `mouseup` are not fired.
- On Windows, pen input comes from `WM_POINTER` messages. Press-and-hold right-click, flicks and the Windows Ink feedback ripples are turned off for the window.
- On macOS, AppKit's tablet events are the pen, and leaving proximity ends its hover.
- On Linux, Wayland compositors that offer `zwp_tablet_v2` deliver pens.
- Each finger on a touch screen is a pointer of its own, `"touch"`, with a `pointerId` that no other pointer has while it is down. There is no fixed limit on contacts at once. The first contact of a touch sequence is primary (`isPrimary`); when it lifts while others are down, none becomes primary until all have lifted.
- A finger cannot hover: `pointerover` and `pointerenter` come just before its `pointerdown`, `pointerout` and `pointerleave` just after its `pointerup` or `pointercancel`. Each pointer event comes before the finger's `TouchEvent` for the same change.
- A finger is captured to the element it went down on, as on the web, until it lifts or a listener calls `releasePointerCapture`. With a `pointerdown` listener on the path, `gotpointercapture` follows it.
- The compatibility mouse events come only after a tap, as in Chrome: one finger that stayed within 15 px and was not joined by another. After its `touchend` the mouse moves to where it lifted (`mouseover`, `mouseenter`, and `mouseout`, `mouseleave` at the previous tap's element), then `mousemove`, `mousedown`, `mouseup` and `click`. The mouse stays there until the next tap or real mouse input. A `preventDefault()` on its `pointerdown` keeps `mousedown`, `mousemove` and `mouseup` from firing; `click` and the mouse boundary events still fire. Two taps within the system's double-click time and distance fire `dblclick`, with `detail` counting the taps.
- A mouse or pen moving while the primary finger is down cancels the finger: it gets `pointercancel` before the mouse's own events.
- Once a finger moves past 15 px and `touch-action` allows a pan that way, the host pans: every finger down gets `pointercancel`, then `pointerout` and `pointerleave`, and no more pointer events until it lifts, as in Chrome. A finger that lands during a pan or a pinch joins it: its `pointerdown` is followed at once by `pointercancel`. This happens even when there is nothing to scroll. Two fingers spreading or pinching past 15 px start a pinch the same way, also after `touch-action` kept the first finger from panning; when one of the two lifts, the finger left can pan. A finger dragging never selects text. A finger that lands on a scrollbar drags it, and one in an open color picker works it, as the mouse does. In an open `<select>` list a finger dragging up or down scrolls the list and a tap picks an option; a list drawn inside the window does not fling. Set `touch-action: none` on what a finger drags to keep its pointer events.
- A finger held still for 500 ms fires `contextmenu` at it, with `button` `2`, as a right click does; there is no `click` when it lifts. Moving past 15 px or a second finger before then stops it, and so does a cancelled `touchstart`.
- `:active` applies while a finger is down and ends when a pan or pinch takes it. After a tap, `:hover` stays on the tapped element until the next touch or real mouse input, as in Chrome.
- On Windows, touch comes from `WM_POINTER` messages, with the contact rectangle and pressure where the screen reports them. A finger held still fires no `pointermove`. A contact Windows cancels, such as a rejected palm, never fires `pointerdown` when it is rejected at once, or fires `pointercancel` when it was already down. Windows does not turn the contacts into mouse input as well.
- On Linux under Wayland, touch comes from the seat's `wl_touch`, each frame of the compositor's events applied at once. `width` and `height` are the contact ellipse's minor and major axes where the compositor sends a shape, and the orientation where it sends one; `wl_touch` has no pressure, so `pressure` reads as for a finger without it. A `wl_touch.cancel` (the compositor taking the touch for a gesture of its own) ends every finger down with `pointercancel`. Wayland does not turn the contacts into mouse input.
- Under Wayland, a first finger landing on a `-webkit-app-region: drag` area moves the window through the compositor, as a mouse press there does, and the page sees no event for it. `startDragging()` and `startResizeDragging()` called from a finger's `pointerdown` hand that finger to the compositor too, and called later the newest finger on the window; it ends for the page with `pointercancel`.

## Examples

### Tell the pen's tip, barrel button and eraser apart

```ts
export function toolFor(e: PointerEvent): "ink" | "select" | "erase" {
  if (e.pointerType !== "pen") return "ink";
  if (e.buttons & 32) return "erase"; // the eraser end: button 5
  if (e.buttons & 2) return "select"; // the barrel button: button 2
  return "ink"; // the tip: button 0
}
```

## Edge cases

- The eraser end presses `button` `5` (`buttons` `32`) and the barrel button `button` `2` (`buttons` `2`), as in browsers. A barrel press fires `contextmenu` as a right click does; cancel it on the drawing surface.
- A pen's hover moves have `buttons` `0` and `pressure` `0`, so a drawing handler can test `buttons` to tell hovering from drawing.

## Limitations

- On macOS and on Linux under X11 the host delivers no touch input; `"touch"` comes on Windows and under Wayland. X11 support is on its way out of Skathi, so its touch (XInput2) will not be built.
- On Linux under X11, a pen moves the core pointer and arrives as the mouse.

## Related

- [PointerEvent](pointer-event.md)
- [PointerEvent.pressure](pointer-event-pressure.md)
- [PointerEvent.getCoalescedEvents()](pointer-event-get-coalesced-events.md)
- [navigator.maxTouchPoints](navigator-max-touch-points.md)
- [Touch hardware](touch-hardware.md)
