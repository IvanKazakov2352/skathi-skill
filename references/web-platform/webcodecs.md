# WebCodecs

> Represents media frames and provides codec interfaces.

Source: https://skathi.land/web-platform/webcodecs/

- Kind: API (Graphics and media)
- Status in Skathi: Partial since 0.9.0
- Platforms: Windows: partial, macOS: partial, Linux: partial

## Behavior

- `VideoFrame` captures a video element, image source or packed RGBA/BGRA buffer for WebGPU. It exposes dimensions, a timestamp, duration, `clone()` and `close()`.

## Edge cases

- `VideoEncoder`, `VideoDecoder`, `AudioEncoder` and `AudioDecoder` are `undefined`.

## Types

### BufferSource

```ts
type BufferSource = ArrayBufferView | ArrayBuffer;
```

### CanvasImageSource

```ts
type CanvasImageSource = HTMLImageElement | HTMLVideoElement | HTMLCanvasElement | ImageBitmap | OffscreenCanvas;
```

## Related

- [WebGPU](webgpu.md)
- [<video>](video.md)
