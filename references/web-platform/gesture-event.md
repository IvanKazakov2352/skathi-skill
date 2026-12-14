# GestureEvent

> A phased trackpad gesture with its cumulative scale and physical modifier keys.

Source: https://skathi.land/web-platform/gesture-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.6.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/GestureEvent
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/uievents.rs)

## Syntax

```ts
interface GestureEvent extends UIEvent {
    readonly scale: number;
    readonly rotation: number;
    readonly clientX: number;
    readonly clientY: number;
    readonly pageX: number;
    readonly pageY: number;
    readonly screenX: number;
    readonly screenY: number;
    readonly ctrlKey: boolean;
    readonly altKey: boolean;
    readonly shiftKey: boolean;
    readonly metaKey: boolean;
}
new GestureEvent(type: string, init?: GestureEventInit): GestureEvent
```

## Behavior

- Desktop trackpad magnification sends gesturestart, gesturechange and gestureend to the element where the gesture began. Read clientX and clientY for the current gesture position.
- A scale update sends Ctrl+wheel to the element under the gesture centre. Cancelling the associated gesture event suppresses that wheel, including when gestureend carries the last change in scale.
- On macOS the trackpad's magnify events are the gesture; `touch-action` does not apply to it. Trackpad rotation and smart zoom (a two-finger double tap) fire nothing.

## Limitations

- The native input backends currently report rotation as 0.

## Types

### GestureEventInit

```ts
interface GestureEventInit extends UIEventInit {
    scale?: number;
    rotation?: number;
    clientX?: number;
    clientY?: number;
    screenX?: number;
    screenY?: number;
    ctrlKey?: boolean;
    altKey?: boolean;
    shiftKey?: boolean;
    metaKey?: boolean;
}
```

## Related

- [WheelEvent](wheel-event.md)
