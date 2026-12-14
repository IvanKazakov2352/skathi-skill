# ResizeObserver

> Reports changes to the size of an element.

Source: https://skathi.land/web-platform/resize-observer/

- Kind: Interface (DOM and events)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- MDN: https://developer.mozilla.org/docs/Web/API/ResizeObserver

## Syntax

```ts
interface ResizeObserver {
    observe(target: Element): void;
    unobserve(target: Element): void;
    disconnect(): void;
}
new ResizeObserver(callback: ResizeObserverCallback): ResizeObserver
```

## Behavior

- Callbacks run after layout, before paint, as in a browser.

## Examples

### Keep a canvas the size of its panel

The callback sees the size this frame lays out, and the new canvas size paints in the same frame.

```vue
<script setup lang="ts">
import { onBeforeUnmount, onMounted, ref } from "vue";

const panel = ref<HTMLElement | null>(null);
const canvas = ref<HTMLCanvasElement | null>(null);
const observer = new ResizeObserver(([entry]) => {
  const { inlineSize, blockSize } = entry!.borderBoxSize[0]!;
  canvas.value!.width = Math.round(inlineSize * devicePixelRatio);
  canvas.value!.height = Math.round(blockSize * devicePixelRatio);
});

onMounted(() => observer.observe(panel.value!));
onBeforeUnmount(() => observer.disconnect());
</script>

<template>
  <div ref="panel" class="chart-panel"><canvas ref="canvas" /></div>
</template>
```

## Edge cases

- When a callback resizes an observed element at or above the tree depth of the elements just reported, that change is delivered next frame and the loop error `ResizeObserver loop completed with undelivered notifications.` is dispatched at the window.

## Limitations

- `contentRect`, `contentBoxSize` and `borderBoxSize` all report the border box, and `contentRect` is at `(0, 0)`.

## Types

### ResizeObserverCallback

```ts
type ResizeObserverCallback = (entries: ResizeObserverEntry[], observer: ResizeObserver) => void;
```

## Related

- [IntersectionObserver](intersection-observer.md)
- [MutationObserver](mutation-observer.md)
