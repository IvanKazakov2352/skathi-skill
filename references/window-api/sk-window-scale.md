# <SkWindow> scale

> The display scale of the pop-out's monitor, `1` until it first paints.

Source: https://skathi.land/window-api/sk-window-scale/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
scale: Ref<number>
```

## Behavior

- It can differ from `devicePixelRatio`, which is the main window's.
- In Svelte, read it with `bind:scale`.

## Examples

### Size a canvas for the pop-out's own display

```vue
<script setup lang="ts">
import { ref, watchEffect } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const win = ref<{ width: number; height: number; scale: number } | null>(null);
const canvas = ref<HTMLCanvasElement | null>(null);

watchEffect(() => {
  if (!win.value || !canvas.value) return;
  canvas.value.width = Math.round(win.value.width * win.value.scale);
  canvas.value.height = Math.round(win.value.height * win.value.scale);
});
</script>

<template>
  <SkWindow ref="win" title="Scope"><canvas ref="canvas" class="scope" /></SkWindow>
</template>
```

## Related

- [<SkWindow @resize>](sk-window-event-resize.md)
- [appWindow.scaleFactor](scale-factor.md)
