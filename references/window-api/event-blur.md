# blur

> Fires on `window` and on `appWindow` when the main window stops being the active window.

Source: https://skathi.land/window-api/event-blur/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/blur_event

## Syntax

```ts
addEventListener("blur", (event: Event) => void)
appWindow.addEventListener("blur", (event: Event) => void)
```

## Behavior

- It also fires when one of the app's own pop-outs becomes active.
- It fires on `window` first, then on `appWindow`.

## Examples

### Close an open menu when the window loses focus

```vue
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";

const open = ref(false);
const close = () => (open.value = false);

onMounted(() => addEventListener("blur", close));
onUnmounted(() => removeEventListener("blur", close));
</script>

<template>
  <button @click="open = !open">Menu</button>
  <ul v-if="open" class="menu"><slot /></ul>
</template>
```

## Related

- [focus](event-focus.md)
- [appWindow.isFocused()](is-focused.md)
- [<SkWindow @blur>](sk-window-event-blur.md)
