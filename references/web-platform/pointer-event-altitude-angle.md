# PointerEvent.altitudeAngle

> The pen's angle above the surface and its direction around it, in radians.

Source: https://skathi.land/web-platform/pointer-event-altitude-angle/

- Kind: Property (DOM and events)
- Status in Skathi: Partial since 0.5.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/PointerEvent/altitudeAngle

## Syntax

```ts
readonly PointerEvent.altitudeAngle: number
```

## Behavior

- `altitudeAngle` is π/2 for an upright pen and `0` for one lying flat; `azimuthAngle` runs clockwise from the positive x axis.
- Both are computed from `tiltX` and `tiltY`, as the specification converts them. A constructed event given only the angles gets the tilt from them.

## Limitations

- On Linux under X11, a pen arrives as the mouse and reads π/2 and `0`.

## Related

- [PointerEvent.tiltX](pointer-event-tilt-x.md)
