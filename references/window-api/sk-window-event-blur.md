# <SkWindow @blur>

> Fires when the pop-out stops being the active window.

Source: https://skathi.land/window-api/sk-window-event-blur/

- Kind: Event (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow @blur="() => void" />
```

## Behavior

- It arrives with the pop-out's next frame.
- In Svelte, it is the `onblur` callback prop.

## Examples

### Close a quick-search window when the user clicks away

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const open = ref(true);
</script>

<template>
  <SkWindow v-if="open" title="Search" activate @blur="open = false" @close="open = false">
    <input class="query" autofocus />
  </SkWindow>
</template>
```

## Related

- [<SkWindow @focus>](sk-window-event-focus.md)
- [blur](event-blur.md)
