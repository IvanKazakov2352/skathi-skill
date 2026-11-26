# <SkWindow chrome>

> Chooses between the OS title bar and a title bar the app draws in the pop-out.

Source: https://skathi.land/window-api/sk-window-chrome/

- Kind: Component prop (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
<SkWindow chrome="default" | "hidden" />
```

## Behavior

- Creation-time: only the value at mount counts. To change it, close and reopen the window, for example with a `:key`, or `{#key}` in Svelte.
- With `"hidden"`, the pop-out has no host buttons and no temporary strip: the app paints an `app-region: drag` area and its own `--window-control` buttons.
- On macOS, with `"hidden"`, the traffic lights stay, centered in `titleBarHeight`.
- A change prints an advisory.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `default` | Supported | 0.2.0 | The OS draws the title bar. `display-mode` is `standalone`. |
| `hidden` | Supported | 0.2.0 | The app draws the title bar. `display-mode` is `window-controls-overlay`. |

## Examples

### A sticky note with its own drag strip

```vue
<script setup lang="ts">
import { ref } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const open = ref(true);
</script>

<template>
  <SkWindow v-if="open" chrome="hidden" :title-bar-height="28" :bounds="{ width: 260, height: 220 }" @close="open = false">
    <header class="strip">
      <button class="close" aria-label="Close">✕</button>
    </header>
    <textarea class="note" />
  </SkWindow>
</template>

<style scoped>
.strip { height: env(titlebar-area-height, 28px); app-region: drag; display: flex; justify-content: flex-end; }
.close { --window-control: close; width: 36px; }
</style>
```

## Related

- [<SkWindow titleBarHeight>](sk-window-title-bar-height.md)
- [app-region](app-region.md)
- [--window-control](window-control.md)
- [@media (display-mode)](display-mode.md)
