# PointerEvent.tangentialPressure

> The barrel pressure of an airbrush-style pen, from -1 to 1.

Source: https://skathi.land/web-platform/pointer-event-tangential-pressure/

- Kind: Property (DOM and events)
- Status in Skathi: Partial since 0.5.0
- Platforms: Windows: partial, macOS: supported, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/PointerEvent/tangentialPressure

## Syntax

```ts
readonly PointerEvent.tangentialPressure: number
```

## Behavior

- On macOS, it is the tablet event's `tangentialPressure`.
- On Linux with Wayland, it is the tablet tool's slider axis.

## Limitations

- On Windows, pen input has no barrel pressure, so it is always `0`.
- On Linux under X11, a pen arrives as the mouse and reads `0`.

## Related

- [PointerEvent.pressure](pointer-event-pressure.md)
