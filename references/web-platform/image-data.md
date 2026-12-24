# ImageData

> The raw RGBA pixels of an area of a canvas.

Source: https://skathi.land/web-platform/image-data/

- Kind: Interface (Graphics and media)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/ImageData
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/platform.rs)

## Syntax

```ts
interface ImageData {
    readonly width: number;
    readonly height: number;
    readonly data: Uint8ClampedArray;
    readonly colorSpace: "srgb";
}
new ImageData(width: number, height: number): ImageData
new ImageData(data: Uint8ClampedArray, width: number, height?: number): ImageData
```

## Examples

### Turn a photo grayscale

```ts
const frame = ctx.getImageData(0, 0, canvas.width, canvas.height);
const px = frame.data;
for (let i = 0; i < px.length; i += 4) {
  const y = 0.2126 * px[i] + 0.7152 * px[i + 1] + 0.0722 * px[i + 2];
  px[i] = px[i + 1] = px[i + 2] = y;
}
ctx.putImageData(frame, 0, 0);
```

### Build a gradient texture from raw pixels

```ts
const width = 256;
const pixels = new Uint8ClampedArray(width * 4);
for (let x = 0; x < width; x++) pixels.set([x, 64, 255 - x, 255], x * 4);
ctx.putImageData(new ImageData(pixels, width), 0, 0);
```

## Edge cases

- `new ImageData(0, h)` throws a `TypeError`, where browsers throw `IndexSizeError`.
- `new ImageData(pixels, width)` wraps `pixels` without copying and derives `height` from its length. A length that is not a multiple of `4 × width` throws a `TypeError`.
- The data must be a `Uint8ClampedArray`; another typed array throws a `TypeError`.

## Related

- [Canvas 2D](canvas-2d.md)
- [ImageBitmap](image-bitmap.md)
