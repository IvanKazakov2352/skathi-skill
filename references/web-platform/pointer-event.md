# PointerEvent

> An event from a pointing device, with its button state and position.

Source: https://skathi.land/web-platform/pointer-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/PointerEvent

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

- Events from the host come from the mouse (`pointerType` `"mouse"`, `pointerId` `1`) or a pen (`"pen"`, `pointerId` `2`). There is no touch input. `isPrimary` is `true`, and `width` and `height` are `1`.
- A mouse reports pressure `0.5` while a button is down and `0` on release. A macOS Force Touch trackpad also reports measured pressure during a press.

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
