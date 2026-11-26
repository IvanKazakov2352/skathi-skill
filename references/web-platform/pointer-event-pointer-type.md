# PointerEvent.pointerType

> The kind of device behind the event: `"mouse"`, `"pen"` or `"touch"`.

Source: https://skathi.land/web-platform/pointer-event-pointer-type/

- Kind: Property (DOM and events)
- Status in Skathi: Partial since 0.5.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/PointerEvent/pointerType

## Behavior

- A stylus reports `"pen"` with `pointerId` `2`, the mouse `"mouse"` with `1`. Each is the primary pointer of its type.
- A pen hovering in range fires `pointerover`, `pointerenter` and `pointermove` with `buttons` `0`; leaving range fires `pointerout` and `pointerleave`.
- The compatibility mouse events follow a pen's pointer events, unless `pointerdown` called `preventDefault()`; then the stroke's `mousedown`, `mousemove` and `mouseup` are not fired.
- On Windows, pen input comes from `WM_POINTER` messages. Press-and-hold right-click, flicks and the Windows Ink feedback ripples are turned off for the window.
- On macOS, AppKit's tablet events are the pen, and leaving proximity ends its hover.
- On Linux, Wayland compositors that offer `zwp_tablet_v2` deliver pens.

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

- No touch input: the host never reports `"touch"`.
- On Linux under X11, a pen moves the core pointer and arrives as the mouse.

## Related

- [PointerEvent](pointer-event.md)
- [PointerEvent.pressure](pointer-event-pressure.md)
- [PointerEvent.getCoalescedEvents()](pointer-event-get-coalesced-events.md)
