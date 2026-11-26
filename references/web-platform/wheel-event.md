# WheelEvent

> An event from a mouse wheel or similar input.

Source: https://skathi.land/web-platform/wheel-event/

- Kind: Interface (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/WheelEvent

## Examples

### Zoom an image with Ctrl+wheel

A listener on an element is not passive, so `preventDefault()` stops the scroll.

```vue
<script setup lang="ts">
import { ref } from "vue";

const zoom = ref(1);

function onWheel(e: WheelEvent) {
  if (!e.ctrlKey) return;
  e.preventDefault();
  zoom.value = Math.min(8, Math.max(0.25, zoom.value * Math.exp(-e.deltaY / 100)));
}
</script>

<template>
  <div class="viewer" @wheel="onWheel">
    <img src="/photo.jpg" :style="{ transform: 'scale(' + zoom + ')' }" />
  </div>
</template>
```

## Edge cases

- `deltaMode` is always `0`: the deltas are in pixels.
- A mouse-wheel notch reports what Chromium reports: 100 on Windows at the system's default of 3 lines to scroll (a line is 100/3 px, so the system setting scales it), 40 per line on macOS, and 120 on Linux. Touchpad deltas are the gesture's own pixels. `input.wheelScrollScale` in [sk.config.json](../sk-config.md#input) changes how far the app scrolls, not these deltas.
- On Windows, Shift+wheel reports its distance in `deltaX` with `deltaY = 0`, using the system's characters-to-scroll setting; Chromium keeps it in `deltaY` with `shiftKey` set.
- A trackpad pinch sets `ctrlKey` and reports `deltaY = -100 * Math.log(scaleStep)`. Alt, Shift and Meta retain their physical state. Each pinch update leaves the scroll position alone.
- A cancelled `wheel` scrolls nothing, neither the element it targets nor a scroll container around it.
- The `wheel` event fires before the `scroll` event it causes.

## Related

- [Event](event.md)
- [CustomEvent](custom-event.md)
- [EventTarget](event-target.md)
- [UIEvent](ui-event.md)
- [MouseEvent](mouse-event.md)
- [PointerEvent](pointer-event.md)
- [KeyboardEvent](keyboard-event.md)
- [GestureEvent](gesture-event.md)
- [FocusEvent](focus-event.md)
- [InputEvent](input-event.md)
- [DragEvent](drag-event.md)
