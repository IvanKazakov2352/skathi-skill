# SK_WINDOW_CREATION_TIME_PROPS

> Lists the `<SkWindow>` props that only take effect when the window opens.

Source: https://skathi.land/window-api/sk-window-creation-time-props/

- Kind: Property (Pop-out windows)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
import { SK_WINDOW_CREATION_TIME_PROPS } from "@skathi-native/runtime";

const SK_WINDOW_CREATION_TIME_PROPS: readonly string[]; // chrome, resizable, maximized, cover, taskbar, focusable, lowLatencySurface
```

## Behavior

- A change of any of them on an open window prints an advisory and does nothing.
- Every other prop is live.

## Examples

### Reopen a pop-out when a creation-time prop changes

A new `key` unmounts the old component and mounts a new one, which opens a new window.

```vue
<script setup lang="ts">
import { computed } from "vue";
import { SkWindow } from "@skathi-native/runtime";

const props = defineProps<{ chrome: "default" | "hidden"; resizable: boolean }>();
const key = computed(() => props.chrome + "|" + props.resizable);
</script>

<template>
  <SkWindow :key="key" title="Preview" :chrome="chrome" :resizable="resizable"><slot /></SkWindow>
</template>
```

## Related

- [<SkWindow>](sk-window.md)
- [<SkWindow resizable>](sk-window-resizable.md)
- [<SkWindow chrome>](sk-window-chrome.md)
