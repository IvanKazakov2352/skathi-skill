# Canvas 2D

> Draws shapes, text and images on a `<canvas>` from script.

Source: https://skathi.land/web-platform/canvas-2d/

- Kind: API (Graphics and media)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/CanvasRenderingContext2D

## Examples

### Draw a sharp sparkline on a high-DPI screen

The bitmap has one pixel per device pixel, and CSS sets the size it is shown at: `.sparkline { width: 320px; height: 80px; }`.

```vue
<script setup lang="ts">
import { onMounted, ref } from "vue";

const props = defineProps<{ values: number[] }>();
const W = 320;
const H = 80;
const dpr = devicePixelRatio;
const canvas = ref<HTMLCanvasElement | null>(null);

onMounted(() => {
  const ctx = canvas.value!.getContext("2d")!;
  ctx.scale(dpr, dpr);
  ctx.strokeStyle = "#4f8cff";
  ctx.lineWidth = 2;
  ctx.beginPath();
  props.values.forEach((v, i) => ctx.lineTo((i / (props.values.length - 1)) * W, H - v * H));
  ctx.stroke();
});
</script>

<template>
  <canvas ref="canvas" class="sparkline" :width="W * dpr" :height="H * dpr" />
</template>
```

### Tint an icon with source-atop

```ts
async function tinted(src: string, color: string): Promise<HTMLCanvasElement> {
  const img = new Image();
  await new Promise((resolve, reject) => {
    img.onload = resolve;
    img.onerror = reject;
    img.src = src;
  });
  const canvas = document.createElement("canvas");
  canvas.width = img.naturalWidth;
  canvas.height = img.naturalHeight;
  const ctx = canvas.getContext("2d")!;
  ctx.drawImage(img, 0, 0);
  ctx.globalCompositeOperation = "source-atop";
  ctx.fillStyle = color;
  ctx.fillRect(0, 0, canvas.width, canvas.height);
  return canvas;
}
```

## Edge cases

- Without CSS `width` and `height`, a canvas lays out at its bitmap size in CSS pixels, 300×150 by default. With them, CSS scales the bitmap.
- Setting `width` or `height`, even to the same value, clears the bitmap and resets the context state.
- `drawImage` of an `<img>` that is still loading draws nothing; of a broken one, it throws `InvalidStateError`. Cross-origin images draw and stay readable: a canvas is never tainted, and `{ alpha: false }` still keeps an alpha channel.
- `filter` applies `blur(<px>)` only; other filter functions log an advisory and draw unfiltered. Color emoji in `fillText` draw as outlines.
- `toBlob` and `toDataURL` encode `image/webp` losslessly and ignore `quality`; an unknown type falls back to PNG. A canvas with zero width or height gives `"data:,"`.

## Types

### CanvasGradient

```ts
interface CanvasGradient {
    addColorStop(offset: number, color: string): void;
}
```

### CanvasImageSource

```ts
type CanvasImageSource = HTMLImageElement | HTMLVideoElement | HTMLCanvasElement | ImageBitmap | OffscreenCanvas;
```

### TextMetrics

```ts
interface TextMetrics {
    readonly width: number;
}
```

## Related

- [OffscreenCanvas](offscreen-canvas.md)
- [Path2D](path2d.md)
- [ImageData](image-data.md)
