# <SkWindow titleBarHeight>

> Sets the height of the title bar area in a pop-out that draws its own title bar.

Source: https://skathi.land/window-api/sk-window-title-bar-height/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow chrome="hidden" :title-bar-height="28" />
```

| Parameter | Type | Description |
| --- | --- | --- |
| `titleBarHeight` (optional) | `number` | Height in CSS px. Default: ``32``. |

## Behavior

- Live: a change on a mounted `<SkWindow>` applies to the open window, shortly after the change.
- It is `env(titlebar-area-height)` inside the pop-out when `chrome` is `"hidden"`.
- On macOS the lights follow height changes while automatic positioning is active.

## Examples

### A compact title bar in a tool window

```vue
<script setup lang="ts">
import { SkWindow } from "@skathi-native/runtime";
</script>

<template>
  <SkWindow chrome="hidden" :title-bar-height="24" title="Layers">
    <header class="bar">Layers</header>
    <slot />
  </SkWindow>
</template>

<style scoped>
.bar { height: env(titlebar-area-height, 24px); app-region: drag; font-size: 11px; }
</style>
```

## Related

- [<SkWindow chrome>](sk-window-chrome.md)
- [env(titlebar-area-*)](env-titlebar-area.md)
