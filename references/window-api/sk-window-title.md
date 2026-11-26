# <SkWindow title>

> Sets the pop-out's OS title.

Source: https://skathi.land/window-api/sk-window-title/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow title="Palette" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `title` (optional) | `string` | The OS caption. Default: ``"Skathi"``. |

## Behavior

- Live: a change on a mounted `<SkWindow>` applies to the open window, shortly after the change.

## Examples

### Show the current tool in the palette's title

```vue
<script setup lang="ts">
import { computed, ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const tool = ref("Brush");
const title = computed(() => "Palette - " + tool.value);
</script>

<template>
  <SkWindow :title="title">
    <button @click="tool = 'Brush'">Brush</button>
    <button @click="tool = 'Eraser'">Eraser</button>
  </SkWindow>
</template>
```

## Related

- [<SkWindow>](sk-window.md)
- [appWindow.title](title.md)
