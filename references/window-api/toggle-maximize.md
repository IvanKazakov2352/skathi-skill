# appWindow.toggleMaximize()

> Maximizes the main window, or restores it if it is maximized.

Source: https://skathi.land/window-api/toggle-maximize/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: supported since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.toggleMaximize(): void
```

Returns: `undefined`.

## Examples

### Maximize from a double-click on a toolbar

An `app-region: drag` area already maximizes on a double-click; use this for areas that do not drag.

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <nav class="toolbar" @dblclick.self="appWindow.toggleMaximize()">
    <slot />
  </nav>
</template>
```

## Related

- [appWindow.maximize()](maximize.md)
- [appWindow.unmaximize()](unmaximize.md)
- [appWindow.isMaximized()](is-maximized.md)
