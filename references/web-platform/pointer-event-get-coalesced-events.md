# PointerEvent.getCoalescedEvents()

> Returns the readings a `pointermove` stands for, oldest first.

Source: https://skathi.land/web-platform/pointer-event-get-coalesced-events/

- Kind: Method (DOM and events)
- Status in Skathi: Supported since 0.5.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/PointerEvent/getCoalescedEvents

## Syntax

```ts
PointerEvent.getCoalescedEvents(): PointerEvent[]
```

## Behavior

- Moves are delivered once a frame. The readings since the last one each come back as a `PointerEvent` with its own position, pressure, tilt, `movementX`/`movementY` and `offsetX`/`offsetY`; the last one matches the event itself.
- On Windows, a pen's readings include the ones Windows batched into a single message (`GetPointerPenInfoHistory`).
- The mouse's moves within a frame are its readings too.
- Each reading's `timeStamp` is when the hardware took it, on the `performance.now()` clock, so it is never later than the `pointermove`'s own. A pen's comes from the platform: on Windows the reading's performance counter (or its message time, when the device leaves that out), on macOS the tablet event's `timestamp`, on Wayland the tool frame's time.
- Events other than `pointermove` return an empty list.

## Examples

### Draw every reading of a fast stroke

Without the coalesced events, a quick stroke is drawn from one frame's position to the next, as a polyline with visible corners.

```ts
export function drawOn(canvas: HTMLCanvasElement) {
  const ctx = canvas.getContext("2d")!;
  let last: PointerEvent | null = null;
  canvas.addEventListener("pointerdown", (e) => {
    e.preventDefault();
    canvas.setPointerCapture(e.pointerId);
    last = e;
  });
  canvas.addEventListener("pointermove", (e) => {
    if (!last) return;
    for (const r of e.getCoalescedEvents()) {
      ctx.lineWidth = 1 + 10 * r.pressure;
      ctx.beginPath();
      ctx.moveTo(last.offsetX, last.offsetY);
      ctx.lineTo(r.offsetX, r.offsetY);
      ctx.stroke();
      last = r;
    }
  });
  canvas.addEventListener("pointerup", () => (last = null));
}
```

## Limitations

- A mouse reading's `timeStamp` is when the host received the move, not a hardware time.

## Related

- [PointerEvent](pointer-event.md)
- [PointerEvent.getPredictedEvents()](pointer-event-get-predicted-events.md)
- [pointerrawupdate](pointerrawupdate.md)
