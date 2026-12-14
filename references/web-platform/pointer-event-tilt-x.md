# PointerEvent.tiltX

> The pen's tilt toward the x and y axes, in whole degrees from -90 to 90.

Source: https://skathi.land/web-platform/pointer-event-tilt-x/

- Kind: Property (DOM and events)
- Status in Skathi: Partial since 0.5.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/PointerEvent/tiltX

## Syntax

```ts
readonly PointerEvent.tiltX: number
```

## Behavior

- `tiltX` leans toward the right, `tiltY` toward the user. Both are `0` for an upright pen and for the mouse.
- On Windows, they are the pen's `POINTER_PEN_INFO` tilt; a pen without tilt sensors reads `0`.
- On macOS, they are the tablet event's `tilt`, scaled from -1..1 to degrees.
- On Linux with Wayland, they are the tablet tool's tilt axis.

## Limitations

- On Linux under X11, a pen arrives as the mouse and reads `0`.

## Related

- [PointerEvent.altitudeAngle](pointer-event-altitude-angle.md)
- [PointerEvent.twist](pointer-event-twist.md)
