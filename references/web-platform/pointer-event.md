# PointerEvent

> An event from a pointing device, with its button state and position.

Source: https://skathi.land/web-platform/pointer-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/PointerEvent
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/uievents.rs)

## Syntax

```ts
interface PointerEvent extends MouseEvent {
    readonly pointerId: number;
    readonly pointerType: string;
    readonly isPrimary: boolean;
    readonly width: number;
    readonly height: number;
    readonly pressure: number;
    readonly tangentialPressure: number;
    readonly tiltX: number;
    readonly tiltY: number;
    readonly twist: number;
    readonly altitudeAngle: number;
    readonly azimuthAngle: number;
    getCoalescedEvents(): PointerEvent[];
    getPredictedEvents(): PointerEvent[];
}
new PointerEvent(type: string, eventInitDict?: PointerEventInit): PointerEvent
```

## Examples

### Drag a splitter even when the pointer leaves it

With capture, moves outside the handle and the release still reach it; the release ends the capture.

```vue
<script setup lang="ts">
import { ref } from "vue";

const sidebarWidth = ref(240);
const dragging = ref(false);

function start(e: PointerEvent) {
  (e.currentTarget as HTMLElement).setPointerCapture(e.pointerId);
  dragging.value = true;
}
const move = (e: PointerEvent) => dragging.value && (sidebarWidth.value = Math.max(160, e.clientX));
</script>

<template>
  <aside :style="{ width: sidebarWidth + 'px' }" />
  <div class="splitter" @pointerdown="start" @pointermove="move" @pointerup="dragging = false" />
</template>
```

## Edge cases

- `setPointerCapture` takes `1`, the mouse, or `2` while a pen is the pointer; any other id throws a `NotFoundError`. Called while no button is down, it does nothing.
- A pen and the mouse share one capture: when the other device takes over, the old capture is released with `lostpointercapture`.
- Removing the element that holds the capture releases it and fires `lostpointercapture`.

## Limitations

- Events from the host come from the mouse (`pointerType` `"mouse"`, `pointerId` `1`), a pen (`"pen"`, `pointerId` `2`) or a finger (`"touch"`, a `pointerId` of its own per contact). The mouse and the pen are always primary; of the fingers, the first contact of a touch sequence is.
- A mouse reports pressure `0.5` while a button is down and `0` on release. A macOS Force Touch trackpad also reports measured pressure during a press.
- `width` and `height` are a finger's contact size where the touch screen reports it, and `1` otherwise and for the mouse and the pen.

## Types

### PointerEventInit

```ts
interface PointerEventInit extends MouseEventInit {
    pointerId?: number;
    pointerType?: string;
    isPrimary?: boolean;
    width?: number;
    height?: number;
    pressure?: number;
    tangentialPressure?: number;
    tiltX?: number;
    tiltY?: number;
    twist?: number;
    altitudeAngle?: number;
    azimuthAngle?: number;
    coalescedEvents?: PointerEvent[];
    predictedEvents?: PointerEvent[];
}
```

## Related

- [Event](event.md)
- [CustomEvent](custom-event.md)
- [EventTarget](event-target.md)
- [UIEvent](ui-event.md)
- [MouseEvent](mouse-event.md)
- [KeyboardEvent](keyboard-event.md)
- [WheelEvent](wheel-event.md)
- [GestureEvent](gesture-event.md)
- [FocusEvent](focus-event.md)
- [InputEvent](input-event.md)
- [DragEvent](drag-event.md)
