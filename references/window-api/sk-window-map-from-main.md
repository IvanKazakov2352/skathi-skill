# <SkWindow> mapFromMain()

> Returns where an element of the main window is, in the pop-out's own coordinates.

Source: https://skathi.land/window-api/sk-window-map-from-main/

- Kind: Exposed member (Pop-out windows)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: not planned
- Skathi only: not part of the web platform. A browser does not have it, and code that uses it fails there.

## Syntax

```ts
mapFromMain(target: SkWindowTarget | null | undefined): SkWindowRect | null
```

| Parameter | Type | Description |
| --- | --- | --- |
| `target` | `SkWindowTarget` | An element of the main window, such as a template ref. |

Returns: `{ x, y, width, height }` in the pop-out's CSS px, relative to its root, or `null` before `@open`, after close, or when either element is not painted.

## Behavior

- It maps through screen coordinates, so it works across monitors with different scales. On macOS that is AppKit's screen space, in points on every display.
- It answers while the pop-out is hidden. For a `cover` window, it measures where the next show will place the window.
- To place a small pop-out at an element, add the result to the `bounds` position the pop-out has now.
- In Svelte, `bind:this` on `<SkWindow>` gives an object with this method.

## Examples

### Spotlight a main-window button from a tutorial overlay

```vue
<script setup lang="ts">
import { computed, ref } from "vue";
import { SkWindow, type SkWindowTarget } from "@skathi-native/runtime";

type Rect = { x: number; y: number; width: number; height: number };

const props = defineProps<{ target: SkWindowTarget | null }>();
const overlay = ref<{ mapFromMain(t: SkWindowTarget | null): Rect | null } | null>(null);
const spot = computed(() => overlay.value?.mapFromMain(props.target) ?? null);
</script>

<template>
  <SkWindow ref="overlay" cover="monitor" backdrop="transparent" ignore-mouse-events :focusable="false">
    <div v-if="spot" class="ring" :style="{ left: spot.x + 'px', top: spot.y + 'px', width: spot.width + 'px', height: spot.height + 'px' }" />
  </SkWindow>
</template>
```

## Limitations

- On Linux, it always returns `null`.

## Related

- [<SkWindow cover>](sk-window-cover.md)
- [<SkWindow> el](sk-window-el.md)
