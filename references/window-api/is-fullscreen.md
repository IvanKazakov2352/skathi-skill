# appWindow.isFullscreen()

> Returns whether the main window is fullscreen, by any route.

Source: https://skathi.land/window-api/is-fullscreen/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.isFullscreen(): boolean
```

Returns: `true` while the window is fullscreen.

## Behavior

- It covers `setFullscreen()`, element fullscreen in the main window and the macOS green button.
- On Windows it follows the request: after `setFullscreen()` on a minimized window it has the new value, and the window switches when it is restored.
- It is reactive.

## Examples

### Hide the title bar in fullscreen

`@media (display-mode: fullscreen)` does the same from CSS.

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <header v-if="!appWindow.isFullscreen()" class="titlebar">Editor</header>
  <main class="content"><slot /></main>
</template>
```

## Related

- [appWindow.setFullscreen()](set-fullscreen.md)
- [fullscreenchange (appWindow)](event-fullscreenchange.md)
- [document.fullscreenElement](fullscreen-element.md)
