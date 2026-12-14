# Image

> Decoded pixels in native memory, straight RGBA8, seen from JS without a copy.

Source: https://skathi.land/std/image/

- Kind: Class (skathi:image)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There decoding and encoding run on the same task threads as on the page and settle in the worker. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/image.rs)

## Syntax

```ts
import { Image } from "skathi:image";

readonly image.width: number
readonly image.height: number
readonly image.pixels: Uint8Array
image.resize(width: number, height: number): Promise<Image>
image.toImageBitmap(): ImageBitmap
image.close(): void
```

## Behavior

- An `Image` comes from [`ImageDecoder.decode()`](image-decoder.md) or from `resize()`; `new Image()` here would be the HTML element, which this class is not, and the class itself has no constructor.
- The memory lives until `close()`, `toImageBitmap()` or until the image is collected. The collector is told the size, but it runs when it decides to: close a large image as soon as you are done with it.
- While `resize()` or [`ImageEncoder.encode()`](image-encoder.md) reads the pixels on a worker, `pixels` is detached, as after a transfer, and reading it throws `InvalidStateError`. Once the last of them settles, `pixels` is a new view of the same memory: take it again rather than keeping an old one.
- `pixels.buffer.transfer()` moves the memory out, and the image counts as closed.
- The codecs are the same Rust code on every platform, so a file decodes to the same pixels on Windows, macOS and Linux.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `width` | Supported | 0.7.0 | In pixels, after the EXIF orientation is applied; 0 once closed. |
| `height` | Supported | 0.7.0 | In pixels; 0 once closed. |
| `pixels` | Supported | 0.7.0 | `width × height × 4` bytes, row by row, R, G, B, A, with straight (not premultiplied) alpha. A view of the native memory: writes change the image. |
| `resize(width, height)` | Supported | 0.7.0 | A new, smaller `Image`, filtered on a worker thread with alpha weighting, so transparent pixels do not bleed their colour into the edges. |
| `toImageBitmap()` | Supported | 0.7.0 | An `ImageBitmap` for `drawImage()`, WebGPU or `<canvas>`, which takes the pixels over without a copy. The image is closed afterwards. |
| `close()` | Supported | 0.7.0 | Frees the pixels and detaches `pixels`. A second call does nothing. |

## Examples

### A thumbnail from a picked file

```ts
import { ImageDecoder, ImageEncoder } from "skathi:image";

export async function thumbnail(file: File): Promise<Uint8Array> {
  const decoder = new ImageDecoder({ data: file.stream(), type: file.type });
  const { image } = await decoder.decode({ maxSide: 256 });
  decoder.close();
  try {
    return await ImageEncoder.encode(image, { type: "image/jpeg", quality: 0.8 });
  } finally {
    image.close();
  }
}
```

### Read a pixel

```ts
const { image } = await decoder.decode();
const at = (y * image.width + x) * 4;
const [r, g, b, a] = image.pixels.subarray(at, at + 4);
```

## Edge cases

- `resize()` rejects with a `RangeError` for a side that is not an integer from 1 to the image's own: it only makes images smaller. It rejects with `InvalidStateError` once the image is closed.
- `toImageBitmap()` throws `InvalidStateError` for a closed image or one a resize or an encode is reading.

## Related

- [ImageDecoder](image-decoder.md)
- [ImageEncoder](image-encoder.md)
- [NativeBuffer](native-buffer.md)
