# <SkWindow activate>

> Sets whether the pop-out takes the keyboard focus when it is shown.

Source: https://skathi.land/window-api/sk-window-activate/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :activate="true" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `activate` (optional) | `boolean` | `true` activates the pop-out on show. Default: ``false``. |

## Behavior

- Live: it is read at each show, the first one and each later one through `visible`.
- With the default `false`, the pop-out appears without taking focus, so a palette does not steal the caret from the main window.
- It is ignored, with an advisory, when `focusable` is `false`.

## Examples

### A command window that takes the keyboard

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const open = ref(false);
</script>

<template>
  <button @click="open = true">Run command…</button>
  <SkWindow v-if="open" title="Run" activate :bounds="{ width: 480, height: 60 }" @close="open = false">
    <input class="command" autofocus @keydown.esc="open = false" />
  </SkWindow>
</template>
```

## Related

- [<SkWindow focusable>](sk-window-focusable.md)
- [<SkWindow visible>](sk-window-visible.md)
- [<SkWindow @focus>](sk-window-event-focus.md)
