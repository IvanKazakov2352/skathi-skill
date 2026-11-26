# <SkWindow> width

> The pop-out's content width in CSS px, `0` until it first paints.

Source: https://skathi.land/window-api/sk-window-width/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
width: Ref<number>
```

## Behavior

- It is updated with each `@resize`.
- In Svelte, read it with `bind:width`.

## Examples

### Show the pop-out's size in the main window

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const win = ref<{ width: number; height: number } | null>(null);
</script>

<template>
  <SkWindow ref="win" title="Canvas"><slot /></SkWindow>
  <span class="size">{{ Math.round(win?.width ?? 0) }} × {{ Math.round(win?.height ?? 0) }}</span>
</template>
```

## Related

- [<SkWindow> height](sk-window-height.md)
- [<SkWindow @resize>](sk-window-event-resize.md)
