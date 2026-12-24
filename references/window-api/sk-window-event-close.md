# <SkWindow @close>

> Fires when the pop-out closes: by the user, by the OS, or because the app unmounts the component.

Source: https://skathi.land/window-api/sk-window-event-close/

- Kind: Event (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow @close="() => void" />
```

## Behavior

- After a close by the user or the OS, unmount the component in the handler, usually by setting its `v-if` flag to `false`. Otherwise the content paints in the main window again.
- When the app unmounts the component, it fires synchronously as the unmount starts, before the OS window is gone.
- It fires at most once per window, and only if the window had opened.
- After it, `windowId` is `0` and prop changes no longer reach a window.
- In Svelte, it is the `onclose` callback prop.

## Examples

### Close the pop-out from its X button

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const detached = ref(false);
</script>

<template>
  <button v-if="!detached" @click="detached = true">Detach player</button>
  <SkWindow v-if="detached" title="Player" @close="detached = false">
    <video src="assets/clip.mp4" autoplay />
  </SkWindow>
</template>
```

## Related

- [<SkWindow>](sk-window.md)
- [<SkWindow @open>](sk-window-event-open.md)
- [<SkWindow @error>](sk-window-event-error.md)
