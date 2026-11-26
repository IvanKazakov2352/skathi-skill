# geometrychange

> Fires on `navigator.windowControlsOverlay` when the title bar area may have moved or resized.

Source: https://skathi.land/window-api/event-geometrychange/

- Kind: Event (Title bar and chrome)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/WindowControlsOverlay/geometrychange_event

## Syntax

```ts
navigator.windowControlsOverlay.addEventListener("geometrychange", (event: Event) => void)
```

## Behavior

- It fires when the window width, the display scale, maximized or fullscreen, the title bar height, the overlay buttons or the removal of the temporary strip change.
- It is a plain `Event`, without the web's `titlebarAreaRect` and `visible` fields; call `getTitlebarAreaRect()`.

## Examples

### Keep a custom title bar in step with the overlay

```vue
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";

const overlay = navigator.windowControlsOverlay;
const width = ref(overlay.getTitlebarAreaRect().width);
const update = () => (width.value = overlay.getTitlebarAreaRect().width);

onMounted(() => overlay.addEventListener("geometrychange", update));
onUnmounted(() => overlay.removeEventListener("geometrychange", update));
</script>

<template>
  <header class="titlebar" :style="{ width: width + 'px' }"><slot /></header>
</template>
```

## Edge cases

- A change of the height alone does not fire it.
- Minimizing hides the area without firing it.

## Related

- [navigator.windowControlsOverlay.ongeometrychange](ongeometrychange.md)
- [navigator.windowControlsOverlay.getTitlebarAreaRect()](get-titlebar-area-rect.md)
- [navigator.windowControlsOverlay](window-controls-overlay.md)
- [resize](event-resize.md)
