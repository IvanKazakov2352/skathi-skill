# resize

> Fires on `window` and on `appWindow` when the main window's content size or display scale changes.

Source: https://skathi.land/window-api/event-resize/

- Kind: Event (Window events)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Window/resize_event

## Syntax

```ts
addEventListener("resize", (event: Event) => void)
appWindow.addEventListener("resize", (event: Event) => void)
```

## Behavior

- It fires when `innerWidth`, `innerHeight` or `devicePixelRatio` changes, at most once a frame. On `window` it also fires once at the first frame.
- It fires on `window` before the other window events of the same frame, and on `appWindow` right after `visibilitychange`.
- `matchMedia()` in the handler already answers for the new size.
- A pop-out's size is `<SkWindow @resize>`.

## Examples

### Collapse the sidebar in a narrow window

```vue
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";

const collapsed = ref(innerWidth < 720);
const update = () => (collapsed.value = innerWidth < 720);

onMounted(() => addEventListener("resize", update));
onUnmounted(() => removeEventListener("resize", update));
</script>

<template>
  <aside class="sidebar" :class="{ collapsed }"><slot /></aside>
</template>
```

## Related

- [window.innerWidth / innerHeight](inner-width.md)
- [window.matchMedia()](match-media.md)
- [<SkWindow @resize>](sk-window-event-resize.md)
- [geometrychange](event-geometrychange.md)
