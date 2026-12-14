# ImageBitmap

> A decoded image that can be drawn on a canvas without delay.

Source: https://skathi.land/web-platform/image-bitmap/

- Kind: Interface (Graphics and media)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- MDN: https://developer.mozilla.org/docs/Web/API/ImageBitmap
- [Rust source](https://github.com/argon-chat/redjs/blob/master/redjs/src/webapi/image.rs)

## Syntax

```ts
interface ImageBitmap {
    readonly width: number;
    readonly height: number;
    close(): void;
}
new ImageBitmap(): ImageBitmap
```

## Examples

### Decode a sprite once and draw it every frame

```ts
const res = await fetch("assets/sprites/ship.png");
const ship = await createImageBitmap(await res.blob());

function frame(t: number) {
  ctx.clearRect(0, 0, canvas.width, canvas.height);
  ctx.drawImage(ship, 100 + Math.sin(t / 500) * 50, 80);
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

## Edge cases

- `close()` frees the pixels: `width` and `height` become 0, and drawing the bitmap throws `InvalidStateError`.
- EXIF orientation is applied when the image is decoded.

## Related

- [createImageBitmap](create-image-bitmap.md)
- [ImageData](image-data.md)
