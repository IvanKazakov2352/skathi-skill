# PointerEvent.pressure

> How hard the pen tip or Force Touch trackpad is pressed, from 0 to 1.

Source: https://skathi.land/web-platform/pointer-event-pressure/

- Kind: Property (DOM and events)
- Status in Skathi: Partial since 0.5.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/PointerEvent/pressure

## Syntax

```ts
readonly PointerEvent.pressure: number
```

## Behavior

- A pen reports `0` while hovering and on `pointerup`. A device without pressure data, such as the mouse, reports `0.5` while a button is down.
- On Windows, it is the pen's `POINTER_PEN_INFO` pressure, 0 to 1024, scaled to 0 to 1; a pen that does not report pressure reads `0.5` while touching.
- On macOS, a pen supplies its tablet pressure. A Force Touch trackpad reports a normal press in the lower half of the range and a force click in the upper half. A change in pressure alone fires a mouse `pointermove`.
- On Linux with Wayland, it is the tablet tool's pressure axis, 0 to 65535, scaled to 0 to 1.
- A finger reports its `POINTER_TOUCH_INFO` pressure, 0 to 1024 scaled to 0 to 1, on a touch screen that measures it, and `0.5` while down on one that does not.

## Examples

### Vary the line width with pressure

```ts
export function strokeWidth(e: PointerEvent): number {
  // The mouse reports 0.5 while pressed, so it draws at the middle width.
  return 1 + 10 * e.pressure * e.pressure;
}
```

## Limitations

- On Linux under X11, a pen arrives as the mouse and reads `0.5` while pressed.

## Related

- [PointerEvent.pointerType](pointer-event-pointer-type.md)
- [PointerEvent.tangentialPressure](pointer-event-tangential-pressure.md)
- [PointerEvent.tiltX](pointer-event-tilt-x.md)
