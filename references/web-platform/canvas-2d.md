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

### Canvas2D

```ts
interface Canvas2D extends CanvasPath {
    fillStyle: string | CanvasGradient | CanvasPattern;
    strokeStyle: string | CanvasGradient | CanvasPattern;
    lineWidth: number;
    miterLimit: number;
    lineDashOffset: number;
    imageSmoothingEnabled: boolean;
    imageSmoothingQuality: "low" | "medium" | "high";
    shadowOffsetX: number;
    shadowOffsetY: number;
    filter: string;
    direction: "ltr" | "rtl" | "inherit";
    letterSpacing: string;
    wordSpacing: string;
    fontKerning: "auto" | "normal" | "none";
    fontStretch: "ultra-condensed" | "extra-condensed" | "condensed" | "semi-condensed" | "normal" | "semi-expanded" | "expanded" | "extra-expanded" | "ultra-expanded";
    fontVariantCaps: "normal" | "small-caps" | "all-small-caps" | "petite-caps" | "all-petite-caps" | "unicase" | "titling-caps";
    textRendering: "auto" | "optimizeSpeed" | "optimizeLegibility" | "geometricPrecision";
    lang: string;
    lineCap: "butt" | "round" | "square";
    lineJoin: "miter" | "round" | "bevel";
    globalAlpha: number;
    globalCompositeOperation: "source-over" | "source-in" | "source-out" | "source-atop" | "destination-over" | "destination-in" | "destination-out" | "destination-atop" | "lighter" | "copy" | "xor" | "multiply" | "screen" | "overlay" | "darken" | "lighten" | "color-dodge" | "color-burn" | "hard-light" | "soft-light" | "difference" | "exclusion" | "hue" | "saturation" | "color" | "luminosity";
    shadowBlur: number;
    shadowColor: string;
    font: string;
    textAlign: "start" | "end" | "left" | "right" | "center";
    textBaseline: "top" | "hanging" | "middle" | "alphabetic" | "ideographic" | "bottom";
    getContextAttributes(): {
        alpha: boolean;
        colorSpace: "srgb";
        desynchronized: false;
        willReadFrequently: boolean;
    };
    isContextLost(): boolean;
    reset(): void;
    save(): void;
    restore(): void;
    scale(x: number, y: number): void;
    rotate(angle: number): void;
    translate(x: number, y: number): void;
    transform(a: number, b: number, c: number, d: number, e: number, f: number): void;
    getTransform(): DOMMatrix;
    setTransform(transform?: DOMMatrix2DInit): void;
    setTransform(a: number, b: number, c: number, d: number, e: number, f: number): void;
    resetTransform(): void;
    createConicGradient(startAngle: number, x: number, y: number): CanvasGradient;
    createPattern(image: CanvasImageSource, repetition: "" | "repeat" | "repeat-x" | "repeat-y" | "no-repeat" | null): CanvasPattern | null;
    createLinearGradient(x0: number, y0: number, x1: number, y1: number): CanvasGradient;
    createRadialGradient(x0: number, y0: number, r0: number, x1: number, y1: number, r1: number): CanvasGradient;
    clearRect(x: number, y: number, w: number, h: number): void;
    fillRect(x: number, y: number, w: number, h: number): void;
    strokeRect(x: number, y: number, w: number, h: number): void;
    beginPath(): void;
    fill(fillRule?: CanvasFillRule): void;
    fill(path: Path2D, fillRule?: CanvasFillRule): void;
    stroke(path?: Path2D): void;
    clip(fillRule?: CanvasFillRule): void;
    clip(path: Path2D, fillRule?: CanvasFillRule): void;
    isPointInPath(x: number, y: number, fillRule?: CanvasFillRule): boolean;
    isPointInPath(path: Path2D, x: number, y: number, fillRule?: CanvasFillRule): boolean;
    isPointInStroke(x: number, y: number): boolean;
    isPointInStroke(path: Path2D, x: number, y: number): boolean;
    fillText(text: string, x: number, y: number, maxWidth?: number): void;
    strokeText(text: string, x: number, y: number, maxWidth?: number): void;
    measureText(text: string): TextMetrics;
    setLineDash(segments: ArrayLike<number>): void;
    getLineDash(): number[];
    createImageData(imageData: ImageData): ImageData;
    createImageData(sw: number, sh: number): ImageData;
    getImageData(sx: number, sy: number, sw: number, sh: number): ImageData;
    putImageData(imageData: ImageData, dx: number, dy: number): void;
    putImageData(imageData: ImageData, dx: number, dy: number, dirtyX: number, dirtyY: number, dirtyWidth: number, dirtyHeight: number): void;
    drawImage(image: CanvasImageSource, dx: number, dy: number): void;
    drawImage(image: CanvasImageSource, dx: number, dy: number, dw: number, dh: number): void;
    drawImage(image: CanvasImageSource, sx: number, sy: number, sw: number, sh: number, dx: number, dy: number, dw: number, dh: number): void;
}
```

### HTMLCanvasElement

```ts
// Stronger typing for getContext()
interface HTMLCanvasElement {
    getContext(contextId: "webgpu"): GPUCanvasContext | null;
}
interface HTMLCanvasElement extends HTMLElement {
    width: number;
    height: number;
    getContext(contextId: "2d", options?: CanvasRenderingContext2DSettings): CanvasRenderingContext2D | null;
}
new HTMLCanvasElement(): HTMLCanvasElement
```

## Related

- [OffscreenCanvas](offscreen-canvas.md)
- [Path2D](path2d.md)
- [ImageData](image-data.md)
