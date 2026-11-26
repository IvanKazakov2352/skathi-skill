# Element.requestFullscreen()

> Shows one element fullscreen in the window that paints it.

Source: https://skathi.land/window-api/request-fullscreen/

- Kind: Method (Main window)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Element/requestFullscreen

## Syntax

```ts
element.requestFullscreen(options?: FullscreenOptions): Promise<void>
```

| Parameter | Type | Description |
| --- | --- | --- |
| `options` (optional) | `FullscreenOptions` | `keyboardLock` and `screen` print an advisory and are ignored; `navigationUI` is ignored. |

Returns: A promise that resolves once `fullscreenchange` has fired and the layout fills the monitor.

## Behavior

- It puts the window that paints the element fullscreen: the main window, or the `<SkWindow>` the element is in.
- No user gesture is needed, unlike in browsers.
- Escape leaves element fullscreen and does not reach the app. Removing the element from the page also leaves it.
- If the window was already fullscreen through `setFullscreen()`, leaving keeps the window fullscreen.
- See the [Fullscreen API](../web-platform/fullscreen-api.md).

## Examples

### A video player with a fullscreen button

```vue
<script setup lang="ts">
import { ref } from "vue";

const player = ref<HTMLElement | null>(null);

function toggle() {
  if (document.fullscreenElement) void document.exitFullscreen();
  else void player.value?.requestFullscreen();
}
</script>

<template>
  <div ref="player" class="player">
    <video src="assets/intro.mp4" controls />
    <button class="fs" @click="toggle">Fullscreen</button>
  </div>
</template>
```

## Edge cases

- It rejects with `TypeError` when the element is not in the page, its window has closed, or another window already holds fullscreen.
- Asking again for the current element resolves at once.
- `fullscreenerror` never fires; the promise rejects instead.

## Related

- [document.exitFullscreen()](exit-fullscreen.md)
- [document.fullscreenElement](fullscreen-element.md)
- [fullscreenchange (element)](event-document-fullscreenchange.md)
- [appWindow.setFullscreen()](set-fullscreen.md)
