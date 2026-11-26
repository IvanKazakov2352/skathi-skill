# GestureEvent

> A phased trackpad gesture with its cumulative scale and physical modifier keys.

Source: https://skathi.land/web-platform/gesture-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/GestureEvent

## Behavior

- Desktop trackpad magnification sends gesturestart, gesturechange and gestureend to the element where the gesture began. Read clientX and clientY for the current gesture position.
- A scale update sends Ctrl+wheel to the element under the gesture centre. Cancelling the associated gesture event suppresses that wheel, including when gestureend carries the last change in scale.

## Limitations

- The native input backends currently report rotation as 0.

## Related

- [WheelEvent](wheel-event.md)
