# <SkWindow visible>

> Hides or shows the pop-out while keeping it open and painted.

Source: https://skathi.land/window-api/sk-window-visible/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :visible="shown" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `visible` (optional) | `boolean` | `false` hides the window. Default: ``true``. |

## Behavior

- Live: a change on a mounted `<SkWindow>` applies to the open window, shortly after the change.
- A hidden pop-out keeps painting, so showing it again takes one frame instead of opening a window.
- On show, the window is placed, painted, then shown, and `@show` fires with the time to the first frame.
- On hide, activation returns to the main window and `@hide` fires.

## Examples

### A quick-look preview that appears at once

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

defineProps<{ file: string }>();
const peeking = ref(false);
</script>

<template>
  <li @keydown.space.prevent="peeking = !peeking" tabindex="0">{{ file }}</li>
  <SkWindow title="Quick Look" :visible="peeking" :bounds="{ width: 640, height: 480 }">
    <img :src="file" class="preview" />
  </SkWindow>
</template>
```

## Limitations

- On Linux under Wayland, a window cannot be hidden: `false` minimizes it, and a pop-out that starts hidden appears when it opens.

## Related

- [<SkWindow @show>](sk-window-event-show.md)
- [<SkWindow @hide>](sk-window-event-hide.md)
- [<SkWindow activate>](sk-window-activate.md)
