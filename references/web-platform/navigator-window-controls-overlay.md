# navigator.windowControlsOverlay

> The area of the title bar that the window controls cover, for an app that draws its own title bar.

Source: https://skathi.land/web-platform/navigator-window-controls-overlay/

- Kind: Property (System integration)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/Navigator/windowControlsOverlay

## Syntax

```ts
readonly navigator.windowControlsOverlay: WindowControlsOverlay
```

## Examples

### Keep the title bar clear of the window buttons

```vue
<script setup lang="ts">
import { onMounted, onUnmounted, ref } from "vue";

const wco = navigator.windowControlsOverlay;
const width = ref(0);
const update = () => (width.value = wco.visible ? wco.getTitlebarAreaRect().width : 0);

onMounted(() => {
  update();
  wco.addEventListener("geometrychange", update);
});
onUnmounted(() => wco.removeEventListener("geometrychange", update));
</script>

<template>
  <header class="titlebar" :style="width ? { width: width + 'px' } : {}">
    <span class="title">Inbox</span>
  </header>
</template>
```

### Fit the title bar with CSS alone

```css
.titlebar {
  position: fixed;
  left: env(titlebar-area-x, 0px);
  top: env(titlebar-area-y, 0px);
  width: env(titlebar-area-width, 100%);
  height: env(titlebar-area-height, 36px);
  app-region: drag;
}
```

## Edge cases

- `visible` is `false`, and `getTitlebarAreaRect()` is all zeros, in fullscreen, while minimized and while the host draws its fallback title bar.
- The rect keeps `x = 0` and loses the width of the window buttons, which sit at the right.
- `getTitlebarAreaRect()` returns a plain object with `x`, `y`, `width`, `height`, `top`, `right`, `bottom` and `left`, not a `DOMRect`.
- `ongeometrychange` runs before the listeners added with `addEventListener`.

## Types

### DOMRect

```ts
interface DOMRect extends DOMRectReadOnly {
    x: number;
    y: number;
    width: number;
    height: number;
}
new DOMRect(x?: number, y?: number, width?: number, height?: number): DOMRect
```
