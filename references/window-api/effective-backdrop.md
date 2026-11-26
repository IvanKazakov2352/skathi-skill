# appWindow.effectiveBackdrop

> Reads the material the main window actually draws, which can differ from the one asked for.

Source: https://skathi.land/window-api/effective-backdrop/

- Kind: Property (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
readonly appWindow.effectiveBackdrop: string
```

## Behavior

- It equals `backdrop`, except `none` when no material is drawn: in macOS native fullscreen, and always on Linux for `mica`, `mica-alt` and `acrylic`.
- `backdropchange` fires when it changes. It is reactive.

## Examples

### Paint a solid background when no material is drawn

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <div class="shell" :class="{ solid: appWindow.effectiveBackdrop === 'none' }">
    <slot />
  </div>
</template>

<style scoped>
.shell.solid {
  background-color: #1f1f1f;
}
</style>
```

## Related

- [appWindow.backdrop](backdrop.md)
- [backdropchange](event-backdropchange.md)
