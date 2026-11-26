# <SkWindow> height

> The pop-out's content height in CSS px, `0` until it first paints.

Source: https://skathi.land/window-api/sk-window-height/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
height: Ref<number>
```

## Behavior

- It is updated with each `@resize`.
- In Svelte, read it with `bind:height`.

## Examples

### Fit a list to the pop-out's height

```vue
<script setup lang="ts">
import { computed, ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const win = ref<{ height: number } | null>(null);
const rows = computed(() => Math.max(1, Math.floor((win.value?.height ?? 0) / 28)));
</script>

<template>
  <SkWindow ref="win" title="Recent">
    <ul><li v-for="n in rows" :key="n">Item {{ n }}</li></ul>
  </SkWindow>
</template>
```

## Related

- [<SkWindow> width](sk-window-width.md)
- [<SkWindow @resize>](sk-window-event-resize.md)
