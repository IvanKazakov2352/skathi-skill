# Pointer Lock

> Hides the cursor and reports raw mouse movement to one element.

Source: https://skathi.land/web-platform/pointer-lock/

- Kind: API (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: planned
- MDN: https://developer.mozilla.org/docs/Web/API/Element/requestPointerLock

## Behavior

- Escape always releases it.

## Examples

### Turn a knob by dragging without the cursor hitting the screen edge

```vue
<script setup lang="ts">
import { ref } from "vue";

const value = ref(50);
const knob = ref<HTMLElement | null>(null);

const lock = () => knob.value!.requestPointerLock().catch(() => {});
const release = () => document.exitPointerLock();
function turn(e: MouseEvent) {
  if (document.pointerLockElement !== knob.value) return;
  value.value = Math.min(100, Math.max(0, value.value - e.movementY * 0.25));
}
</script>

<template>
  <div ref="knob" class="knob" @mousedown="lock" @mouseup="release" @mousemove="turn">{{ Math.round(value) }}</div>
</template>
```

## Edge cases

- A request without a user gesture fires `pointerlockerror` and rejects with a `NotAllowedError`.
- While locked, every move reaches the locked element with its `movementX` and `movementY`, and `clientX` and `clientY` stay where the lock started.
- Escape releases the lock before your listeners hear the key, and only a new gesture can lock again.
- Removing the locked element releases the lock; a second `exitPointerLock()` does nothing.

## Limitations

- Unavailable on Wayland.
