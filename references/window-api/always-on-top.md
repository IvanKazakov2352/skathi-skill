# appWindow.alwaysOnTop

> Reads or sets whether the main window stays above other windows.

Source: https://skathi.land/window-api/always-on-top/

- Kind: Property (Main window)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported since 0.2.0, macOS: supported since 0.3.0, Linux: partial since 0.3.0
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
appWindow.alwaysOnTop: boolean
```

## Behavior

- The window stays above other windows without being activated.
- The initial value is `window.alwaysOnTop` from `sk.config.json`. It is reactive. Pair it with visibleOnAllWorkspaces for a player over fullscreen Spaces on macOS.

## Examples

### A pin button for a mini player

```vue
<script setup lang="ts">
import { appWindow } from "skathi:app";
</script>

<template>
  <button
    class="pin"
    :aria-pressed="appWindow.alwaysOnTop"
    @click="appWindow.alwaysOnTop = !appWindow.alwaysOnTop"
  >
    {{ appWindow.alwaysOnTop ? "Unpin" : "Keep on top" }}
  </button>
</template>
```

## Limitations

- On Linux under Wayland, setting `true` prints an advisory, and the getter stays `false`.

## Related

- [window.alwaysOnTop](config-window-always-on-top.md)
- [<SkWindow alwaysOnTop>](sk-window-always-on-top.md)
