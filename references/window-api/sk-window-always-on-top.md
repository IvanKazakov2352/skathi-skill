# <SkWindow alwaysOnTop>

> Keeps the pop-out above other windows.

Source: https://skathi.land/window-api/sk-window-always-on-top/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :always-on-top="true" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `alwaysOnTop` (optional) | `boolean` | Whether the pop-out stays on top. Default: ``false``. |

## Behavior

- Live: a change on a mounted `<SkWindow>` applies to the open window, shortly after the change.
- The pop-out is not activated by it. It is applied again each time the window is shown.

## Examples

### A pinnable mini player

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const pinned = ref(true);
</script>

<template>
  <SkWindow title="Now playing" :always-on-top="pinned" :bounds="{ width: 320, height: 180 }">
    <video src="assets/episode.mp4" autoplay />
    <button @click="pinned = !pinned">{{ pinned ? "Unpin" : "Pin" }}</button>
  </SkWindow>
</template>
```

## Limitations

- On Linux under Wayland, it does nothing.

## Related

- [appWindow.alwaysOnTop](always-on-top.md)
- [<SkWindow taskbar>](sk-window-taskbar.md)
