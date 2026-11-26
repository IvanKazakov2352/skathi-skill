# window.screenX / screenY

> Reads the position of the main window's top-left corner on the screen, in CSS px.

Source: https://skathi.land/window-api/screen-x/

- Kind: Property (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/Window/screenX

## Syntax

```ts
readonly window.screenX: number
readonly window.screenY: number
readonly window.screenLeft: number
readonly window.screenTop: number
```

## Behavior

- `screenLeft` and `screenTop` are the same values. They come from the last frame and are not reactive.

## Examples

### Open a pop-out next to the main window

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const open = ref(false);
const at = ref({ x: 0, y: 0, width: 280, height: 400 });

function openInspector() {
  at.value = { ...at.value, x: screenX + outerWidth + 8, y: screenY };
  open.value = true;
}
</script>

<template>
  <button @click="openInspector">Inspector</button>
  <SkWindow v-if="open" title="Inspector" :bounds="at" @close="open = false"><slot /></SkWindow>
</template>
```

## Limitations

- On macOS, the position is relative to the screen the window is on, and it is the content bounds.
- On Linux under Wayland, the position is not reported reliably.

## Related

- [appWindow.getBounds()](get-bounds.md)
- [window.moveTo()](move-to.md)
- [move](event-move.md)
