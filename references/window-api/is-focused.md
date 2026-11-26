# appWindow.isFocused()

> Returns whether the main window is the active window.

Source: https://skathi.land/window-api/is-focused/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.isFocused(): boolean
```

Returns: `true` while the main window is active.

## Behavior

- It is `false` while one of the app's own pop-outs is active.
- It is reactive.

## Examples

### Dim the title bar while the window is inactive

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <header class="titlebar" :class="{ inactive: !appWindow.isFocused() }">Notes</header>
</template>

<style scoped>
.titlebar.inactive {
  opacity: 0.6;
}
</style>
```

## Related

- [focus](event-focus.md)
- [blur](event-blur.md)
- [document.hasFocus()](document-has-focus.md)
- [<SkWindow @focus>](sk-window-event-focus.md)
