# Fullscreen API

> Shows an element, or the whole window, in full screen.

Source: https://skathi.land/web-platform/fullscreen-api/

- Kind: API (DOM and events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Element/requestFullscreen

## Examples

### Toggle a viewer between windowed and full screen

```vue
<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from "vue";

const viewer = ref<HTMLElement | null>(null);
const isFull = ref(false);
const sync = () => (isFull.value = document.fullscreenElement === viewer.value);

const toggle = () => (isFull.value ? document.exitFullscreen() : viewer.value!.requestFullscreen());
onMounted(() => document.addEventListener("fullscreenchange", sync));
onBeforeUnmount(() => document.removeEventListener("fullscreenchange", sync));
</script>

<template>
  <div ref="viewer" class="viewer">
    <button class="corner" @click="toggle">{{ isFull ? "Exit full screen" : "Full screen" }}</button>
  </div>
</template>
```

## Edge cases

- The promise resolves once the window has resized and laid out, a frame or two after `fullscreenchange`.
- Removing the full-screen element from the tree exits full screen.
- `requestFullscreen()` on a detached element rejects with a `TypeError`. No user gesture is needed.
- If the window was already full screen before the request, exiting keeps it full screen.
- `document.fullscreenEnabled` is always `true`.
