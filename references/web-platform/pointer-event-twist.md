# PointerEvent.twist

> The pen's rotation about its own axis, in whole degrees from 0 to 359.

Source: https://skathi.land/web-platform/pointer-event-twist/

- Kind: Property (DOM and events)
- Status in Skathi: Partial since 0.5.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/PointerEvent/twist

## Syntax

```ts
readonly PointerEvent.twist: number
```

## Behavior

- On Windows, it is the pen's `POINTER_PEN_INFO` rotation; most pens do not report one and read `0`.
- On macOS, it is the tablet event's `rotation`.
- On Linux with Wayland, it is the tablet tool's rotation axis.

## Limitations

- On Linux under X11, a pen arrives as the mouse and reads `0`.

## Related

- [PointerEvent.tiltX](pointer-event-tilt-x.md)
