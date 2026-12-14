# resize

> Accepts `none`. Native boxes have no resize handle.

Source: https://skathi.land/css/resize/

- Kind: Property (Interaction)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/CSS/Reference/Properties/resize

## Behavior

- There is no user-resize affordance.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `none` | Supported | 0.2.0 | Boxes have no resize handle. |
| `horizontal, vertical or both` | Not planned | 0.2.0 |  |
| `both` | Unsupported | 0.2.0 | Not applied by the app stylesheet mapper. |

## Examples

### Instead: resize a sidebar with a drag handle

Pointer capture keeps the moves coming to the handle while the pointer is outside it.

```vue
<script setup lang="ts">
import { ref } from "vue";

const width = ref(260);
let startX = 0;
let startWidth = 0;

function onDown(e: PointerEvent) {
  startX = e.clientX;
  startWidth = width.value;
  (e.currentTarget as HTMLElement).setPointerCapture(e.pointerId);
}

function onMove(e: PointerEvent) {
  if (!(e.currentTarget as HTMLElement).hasPointerCapture(e.pointerId)) return;
  width.value = Math.max(180, startWidth + e.clientX - startX);
}
</script>

<template>
  <aside class="sidebar" :style="{ width: width + 'px' }">
    <div class="resize-handle" @pointerdown="onDown" @pointermove="onMove" />
  </aside>
</template>
```

## Edge cases

- `resize: none` is accepted; for any other value, such as `both`, `CSS.supports()` returns `false` and no resize corner is drawn.

## Instead

Build a drag handle with pointer events.
