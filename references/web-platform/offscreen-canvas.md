# OffscreenCanvas

> A canvas that is not attached to the document.

Source: https://skathi.land/web-platform/offscreen-canvas/

- Kind: Interface (Graphics and media)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/OffscreenCanvas
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/canvas2d/context.rs)

## Syntax

```ts
interface OffscreenCanvas {
    getContext(contextId: "webgpu"): GPUCanvasContext | null;
}
interface OffscreenCanvas extends EventTarget {
    width: number;
    height: number;
    getContext(contextId: "2d", options?: CanvasRenderingContext2DSettings): OffscreenCanvasRenderingContext2D | null;
    getContext(contextId: "webgl" | "webgl2" | "bitmaprenderer"): null;
    convertToBlob(options?: ImageEncodeOptions): Promise<Blob>;
    transferToImageBitmap(): ImageBitmap;
}
new OffscreenCanvas(width: number, height: number): OffscreenCanvas
```

## Behavior

- `getContext("2d")` and `getContext("webgpu")`; `convertToBlob` and `transferToImageBitmap` work with either.

## Examples

### Make a JPEG thumbnail off screen

```ts
async function thumbnail(bitmap: ImageBitmap, size = 256): Promise<Blob> {
  const scale = size / Math.max(bitmap.width, bitmap.height);
  const canvas = new OffscreenCanvas(Math.round(bitmap.width * scale), Math.round(bitmap.height * scale));
  const ctx = canvas.getContext("2d")!;
  ctx.drawImage(bitmap, 0, 0, canvas.width, canvas.height);
  return canvas.convertToBlob({ type: "image/jpeg", quality: 0.85 });
}
```

### Pre-render a sprite once and stamp it many times

```ts
const sprite = new OffscreenCanvas(32, 32);
const sctx = sprite.getContext("2d")!;
sctx.fillStyle = "#f5b301";
sctx.beginPath();
sctx.arc(16, 16, 14, 0, Math.PI * 2);
sctx.fill();
const dot = sprite.transferToImageBitmap();

for (const p of particles) ctx.drawImage(dot, p.x - 16, p.y - 16);
```

## Edge cases

- `transferToImageBitmap()` leaves the canvas blank. Without a context it throws `InvalidStateError`.
- `convertToBlob` on a canvas with zero width or height rejects with `IndexSizeError`.
- `getContext("webgl")`, `"webgl2"` and `"bitmaprenderer"` return `null`; an unknown ID throws a `TypeError`.
- A second `getContext` call with a different kind returns `null`.

## Types

### CanvasRenderingContext2DSettings

```ts
interface CanvasRenderingContext2DSettings {
    alpha?: boolean;
    willReadFrequently?: boolean;
}
```

### ImageEncodeOptions

```ts
interface ImageEncodeOptions {
    type?: string;
    quality?: number;
}
```

### OffscreenCanvasRenderingContext2D

```ts
interface OffscreenCanvasRenderingContext2D extends CanvasRenderingContext2D {
    readonly canvas: OffscreenCanvas;
}
```

## Related

- [Canvas 2D](canvas-2d.md)
- [WebGPU](webgpu.md)
