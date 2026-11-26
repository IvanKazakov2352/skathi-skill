# <SkWindow fullResolution>

> Keeps images in the pop-out at their full decoded resolution.

Source: https://skathi.land/window-api/sk-window-full-resolution/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow :full-resolution="true" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `fullResolution` (optional) | `boolean` | `true` keeps the full decode. Default: ``false``. |

## Behavior

- Live: a change on a mounted `<SkWindow>` applies to the open window, shortly after the change.
- By default, an image drawn small keeps a reduced copy in memory. With `true`, images shown in this window keep the full decode.
- It takes effect at the next memory sweep.

## Examples

### A photo viewer that zooms without blur

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";

defineProps<{ photo: string }>();
</script>

<template>
  <SkWindow title="Viewer" full-resolution :bounds="{ width: 1024, height: 768 }">
    <img :src="photo" class="photo" />
  </SkWindow>
</template>
```

## Related

- [<SkWindow>](sk-window.md)
