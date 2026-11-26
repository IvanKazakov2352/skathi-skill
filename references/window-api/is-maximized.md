# appWindow.isMaximized()

> Returns whether the main window is maximized.

Source: https://skathi.land/window-api/is-maximized/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.isMaximized(): boolean
```

Returns: `true` while the window is maximized.

## Behavior

- It is reactive and re-reads the window first, so it is exact right after `maximize()`.
- On macOS, it is `true` while the window is zoomed.

## Examples

### Swap the maximize glyph in a custom title bar

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <button class="max" :title="appWindow.isMaximized() ? 'Restore' : 'Maximize'">
    {{ appWindow.isMaximized() ? "❐" : "□" }}
  </button>
</template>

<style scoped>
.max {
  --window-control: maximize;
}
</style>
```

## Related

- [appWindow.maximize()](maximize.md)
- [appWindow.toggleMaximize()](toggle-maximize.md)
- [maximize](event-maximize.md)
- [unmaximize](event-unmaximize.md)
