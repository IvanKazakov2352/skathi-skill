# <SkWindow> windowId

> The pop-out's window id, `0` before `@open` and after `@close`.

Source: https://skathi.land/window-api/sk-window-window-id/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
windowId: Ref<number>
```

## Behavior

- In Svelte, read it with `bind:windowId`.

## Examples

### Show the window id in a debug overlay

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const win = ref<{ windowId: number } | null>(null);
</script>

<template>
  <SkWindow ref="win" title="Inspector"><slot /></SkWindow>
  <small class="debug">inspector window {{ win?.windowId ?? 0 }}</small>
</template>
```

## Related

- [<SkWindow @open>](sk-window-event-open.md)
