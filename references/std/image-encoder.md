# ImageEncoder

> Encodes an `Image` or an `ImageBitmap` to a PNG, JPEG, WebP, GIF, ICO, TIFF or other image file on a worker thread.

Source: https://skathi.land/std/image-encoder/

- Kind: Class (skathi:image)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There decoding and encoding run on the same task threads as on the page and settle in the worker. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/image.rs)

## Syntax

```ts
import { ImageEncoder } from "skathi:image";

static ImageEncoder.encode(image: Image | ImageBitmap, options: { type: EncodableImageType; quality?: number }): Promise<Uint8Array>
static ImageEncoder.isTypeSupported(type: string): boolean
```

| Parameter | Type | Description |
| --- | --- | --- |
| `image` | `Image \| ImageBitmap` | The pixels to write. |
| `options.type` | `EncodableImageType` | One of the types below. The aliases `ImageDecoder` takes work here too and write the same file. |
| `options.quality` (optional) | `number` | From 0 to 1, for JPEG only. Default: `0.92`. |

## Behavior

- PNG, JPEG and WebP use the encoder `canvas.toBlob()` and `OffscreenCanvas.convertToBlob()` use, run on a worker thread and without a canvas.
- Each type writes a single image: an animated GIF or an icon of several sizes is not made here.
- The file comes back as a `Uint8Array` over native memory, without a copy.
- An `Image` is encoded in place: its `pixels` are detached until the promise settles. An `ImageBitmap` is copied first and can be used meanwhile.
- There is no web standard for encoding an image without a canvas, so the name is Skathi's own.
- The codecs are the same Rust code on every platform, so a file decodes to the same pixels on Windows, macOS and Linux.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `image/png` | Supported | 0.7.0 | Lossless, with alpha. |
| `image/jpeg` | Supported | 0.7.0 | No alpha: translucent pixels are composited onto black first, as `canvas.toBlob()` does. |
| `image/webp` | Supported | 0.7.0 | Lossless only, with alpha; `quality` is ignored. |
| `image/gif` | Supported | 0.7.0 | One frame. Up to 256 colours are kept exactly; more are reduced to a palette of 256. Alpha is all or nothing: a pixel with any opacity becomes opaque. |
| `image/x-icon` | Supported | 0.7.0 | One image, with alpha, up to 256 pixels a side; a larger one rejects with `EncodingError`, so resize it first. |
| `image/bmp` | Supported | 0.7.0 | 32 bits per pixel, with alpha. |
| `image/qoi` | Supported | 0.7.0 | Lossless, with alpha. |
| `image/tiff` | Supported | 0.7.0 | Uncompressed, with alpha. |
| `image/x-tga` | Supported | 0.7.0 | With alpha. |
| `image/x-portable-anymap` | Supported | 0.7.0 | A binary PAM (`P7`, `RGB_ALPHA`), which keeps alpha; PPM has none. Readers that take only PBM, PGM and PPM do not open it. |
| `image/x-farbfeld` | Supported | 0.7.0 | With alpha; each 8-bit sample is widened to 16 bits. |
| `image/vnd.radiance` | Supported | 0.7.0 | No alpha, which is dropped. The 8-bit values are written as 0 to 1, with no conversion to linear light, so the file holds nothing brighter than white. |
| `image/svg+xml` | Not planned | 0.7.0 | Decoded but not encoded: `encode()` rejects with `NotSupportedError`. |
| `image/vnd-ms.dds` | Not planned | 0.7.0 | Decoded but not encoded. |

## Examples

### Save a screenshot of a canvas as PNG

```ts
import { ImageEncoder } from "skathi:image";

const bitmap = await createImageBitmap(canvas);
const png = await ImageEncoder.encode(bitmap, { type: "image/png" });
bitmap.close();
```

## Edge cases

- `encode()` rejects with `NotSupportedError` for a type it does not write, `EncodingError` for an icon over 256 pixels a side, a `RangeError` for a `quality` outside 0 to 1, a `TypeError` for a source that is not an image, and `InvalidStateError` for a closed `Image` or `ImageBitmap`.

## Types

### EncodableImageType

What `ImageEncoder` writes; an alias is answered with the first type of its group.

```ts
export type EncodableImageType = "image/png" | "image/jpeg" | "image/webp" | "image/gif" | "image/bmp" | "image/x-icon" | "image/vnd.microsoft.icon" | "image/tiff" | "image/x-portable-anymap" | "image/x-portable-bitmap" | "image/x-portable-graymap" | "image/x-portable-pixmap" | "image/qoi" | "image/x-tga" | "image/x-targa" | "image/vnd.radiance" | "image/x-farbfeld";
```

## Related

- [Image](image.md)
- [ImageDecoder](image-decoder.md)
