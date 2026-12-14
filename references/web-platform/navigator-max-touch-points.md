# navigator.maxTouchPoints

> How many touch contacts the device reports at once.

Source: https://skathi.land/web-platform/navigator-max-touch-points/

- Kind: Property (System integration)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/maxTouchPoints

## Syntax

```ts
readonly navigator.maxTouchPoints: number
```

## Behavior

- On Windows, it is the most contacts any digitizer reports (`SM_MAXIMUMTOUCHES`), and `0` without a touch digitizer that is ready, also with only a pen tablet, as in Chrome. It is read again after Windows reports a device or settings change, so plugging in or removing a touch screen changes it.
- On Linux under Wayland, it is `10` while the seat has a touch capability and `0` without one, followed as the compositor adds or removes it. No Wayland protocol says how many contacts a screen tracks, and the input devices themselves are not readable by an app, so this is Chromium's fixed figure for Wayland.
- On macOS it is always `0`, as in browsers there: Macs have no touch screens, the trackpad is the mouse, and a touch display's driver gives macOS mouse input.

## Limitations

- On Linux under X11 it is `0`: the host does not deliver touch input there.

## Related

- [PointerEvent.pointerType](pointer-event-pointer-type.md)
- [Touch hardware](touch-hardware.md)
