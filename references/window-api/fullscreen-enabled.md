# document.fullscreenEnabled

> Reports whether elements can go fullscreen; it is always `true`.

Source: https://skathi.land/window-api/fullscreen-enabled/

- Kind: Property (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Document/fullscreenEnabled

## Syntax

```ts
readonly document.fullscreenEnabled: true
```

## Examples

### Show the fullscreen button only where it works

The same component runs in a browser preview, where the value can be `false`.

```vue
<script setup lang="ts">
const canFullscreen = document.fullscreenEnabled;
const emit = defineEmits<{ fullscreen: [] }>();
</script>

<template>
  <button v-if="canFullscreen" class="fs" @click="emit('fullscreen')">Fullscreen</button>
</template>
```

## Related

- [Element.requestFullscreen()](request-fullscreen.md)
