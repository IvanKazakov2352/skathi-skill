# <SkWindow @hide>

> Fires when the pop-out is hidden through `visible`.

Source: https://skathi.land/window-api/sk-window-event-hide/

- Kind: Event (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: supported since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow @hide="() => void" />
```

## Behavior

- It fires when `visible` goes from `true` to `false`.
- In Svelte, it is the `onhide` callback prop.

## Examples

### Pause a preview when it is hidden

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

defineProps<{ peeking: boolean }>();
const video = ref<HTMLVideoElement | null>(null);
</script>

<template>
  <SkWindow title="Preview" :visible="peeking" @hide="video?.pause()">
    <video ref="video" src="assets/clip.mp4" />
  </SkWindow>
</template>
```

## Related

- [<SkWindow visible>](sk-window-visible.md)
- [<SkWindow @show>](sk-window-event-show.md)
