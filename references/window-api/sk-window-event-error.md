# <SkWindow @error>

> Fires when the pop-out's OS window could not be opened.

Source: https://skathi.land/window-api/sk-window-event-error/

- Kind: Event (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow @error="(message: string) => void" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `message` | `string` | Why the system refused the window, for a log. |

## Behavior

- It fires instead of `open`, and no `close` follows. The content paints in the main window again.
- To try again, mount the component again, for example with a new `:key`.
- Unmounting the component before the window has opened is not an error.
- In Svelte, it is the `onerror` callback prop.

## Examples

### Put the panel back in the dock

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const detached = ref(false);
function failed(message: string) {
  console.warn("The panel stays docked:", message);
  detached.value = false;
}
</script>

<template>
  <SkWindow v-if="detached" title="Layers" @close="detached = false" @error="failed">
    <LayersPanel />
  </SkWindow>
  <aside v-else><LayersPanel /></aside>
</template>
```

## Related

- [<SkWindow @open>](sk-window-event-open.md)
- [<SkWindow @close>](sk-window-event-close.md)
