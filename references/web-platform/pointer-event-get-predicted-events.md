# PointerEvent.getPredictedEvents()

> Returns positions the pointer is expected to reach next.

Source: https://skathi.land/web-platform/pointer-event-get-predicted-events/

- Kind: Method (DOM and events)
- Status in Skathi: Supported since 0.5.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/PointerEvent/getPredictedEvents

## Syntax

```ts
PointerEvent.getPredictedEvents(): PointerEvent[]
```

## Behavior

- A `pointermove` from a pen or the mouse lists where the pointer is expected after its last reading: up to three predictions, 1/180 s apart, so at most about 17 ms ahead. Each has the predicted position, `movementX`/`movementY` from the one before and the predicted time as `timeStamp`; pressure, tilt and the buttons are the event's own.
- The predictor is the Kalman predictor of Google's ink stroke modeler, with the parameters of its tests. How many predictions a move gets depends on its confidence: it grows over a stroke's first 20 readings and falls when the pointer moves slower than about 3 cm/s, when the filter's estimate strays from the latest reading, and when the predicted path curves away from a straight line, so the list shortens or empties on slow movement, sharp turns and braking instead of overshooting.
- It starts once a stroke has four readings and starts over on a press, a release, leaving the window or a pause of more than 20 ms; until then the list is empty.
- A constructed event returns the `predictedEvents` it was given.

## Related

- [PointerEvent.getCoalescedEvents()](pointer-event-get-coalesced-events.md)
