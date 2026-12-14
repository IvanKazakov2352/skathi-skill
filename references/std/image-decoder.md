# ImageDecoder

> Decodes PNG, JPEG, WebP, GIF, BMP, ICO, TIFF, SVG and more on worker threads, frame by frame, in the shape of WebCodecs' `ImageDecoder`.

Source: https://skathi.land/std/image-decoder/

- Kind: Class (skathi:image)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There decoding and encoding run on the same task threads as on the page and settle in the worker. [Workers](../guides/workers.md)
- [Rust source](https://github.com/argon-chat/skathi/blob/master/crates/sk-app/src/stdlib/image.rs)

## Syntax

```ts
import { ImageDecoder } from "skathi:image";

new ImageDecoder(init: { data: BufferSource | NativeBuffer | ReadableStream<Uint8Array>; type: string })
static ImageDecoder.isTypeSupported(type: string): Promise<boolean>

readonly decoder.type: string
readonly decoder.complete: boolean
readonly decoder.tracks: { readonly frameCount: number; readonly animated: boolean; readonly ready: Promise<void> }
decoder.info(): Promise<ImageInfo>  // { width, height, orientation }
decoder.decode(options?: { frameIndex?: number; maxSide?: number }): Promise<{ image: Image; complete: boolean }>
decoder.close(): void
```

| Parameter | Type | Description |
| --- | --- | --- |
| `init.data` | `BufferSource \| NativeBuffer \| ReadableStream<Uint8Array>` | The file. Bytes are copied when the decoder is made, so the source can be reused or freed at once; a stream is read to its end, and decoding waits for it. |
| `init.type` | `string` | The file's MIME type, which picks the decoder: one of the types below, or an alias listed with it. The bytes are not sniffed. |
| `options.frameIndex` (optional) | `number` | The frame of an animation. A still image has frame 0 only. Default: `0`. |
| `options.maxSide` (optional) | `number` | Decodes a copy no larger than this on its longer side, with the aspect ratio kept. A smaller image is returned as it is. |

## Behavior

- Decoding runs on worker threads, never on the thread that runs your code and draws the window, so even a large photo does not stall a frame. The promise settles in a later frame.
- A photo and each composited APNG or animated WebP frame are turned upright by their EXIF orientation. Decode at full size to get the dimensions returned by `info()`.
- The decoded image is straight RGBA8 in native memory: a 16-bit PNG is reduced to 8 bits, and a grayscale or palette image is expanded.
- Decoding frame N of an animation decodes the frames before it too, since each one is drawn over the last. To show every frame, decode them in order.
- Unlike WebCodecs, `decode()` resolves with an [`Image`](image.md) instead of a `VideoFrame`, and `tracks` is the one track an image file has.
- A file is untrusted input. Images up to 16384 pixels a side and 67,108,864 pixels in all are decoded; the dimensions are checked before the pixels are allocated, so a file that claims more fails with `EncodingError` instead of taking the memory. Data longer than 256 MiB is refused.
- An animation is decoded up to 4,294,967,296 composited pixels (frames times the pixels of the canvas); counting or decoding past that fails with `EncodingError`.
- The codecs are the same Rust code on every platform, so a file decodes to the same pixels on Windows, macOS and Linux.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `image/png` | Supported | 0.7.0 | Including APNG animations. |
| `image/jpeg` | Supported | 0.7.0 | Baseline and progressive. |
| `image/webp` | Supported | 0.7.0 | Lossy, lossless and animated. |
| `image/gif` | Supported | 0.7.0 | Every frame, composited onto the canvas as a browser shows it. |
| `image/bmp` | Supported | 0.7.0 |  |
| `image/x-icon` | Supported | 0.7.0 | Alias `image/vnd.microsoft.icon`. One image of the icon: the one with the most bits per pixel, then the largest; of equals, the last listed. A `.cur` cursor reads the same way. |
| `image/tiff` | Supported | 0.7.0 | The first page. 16-bit samples are reduced to 8 bits. |
| `image/x-portable-anymap` | Supported | 0.7.0 | Aliases `image/x-portable-bitmap`, `image/x-portable-graymap` and `image/x-portable-pixmap`: PBM, PGM, PPM and PAM, binary or text. |
| `image/svg+xml` | Supported | 0.7.0 | Drawn at the SVG's own `width` and `height` (its `viewBox`, or 100 × 100, without them), or straight at the smaller `maxSide` size, and at most 8192 pixels a side. Text is drawn in the system fonts, as `<img>` draws it. One frame; animation is not run. |
| `image/qoi` | Supported | 0.7.0 |  |
| `image/x-tga` | Supported | 0.7.0 | Alias `image/x-targa`. |
| `image/vnd.radiance` | Supported | 0.7.0 | Radiance HDR. Values are scaled 0 to 1 onto 0 to 255 with no tone mapping: anything brighter than 1 is clipped to white. |
| `image/x-farbfeld` | Supported | 0.7.0 | 16-bit samples are reduced to 8 bits. |
| `image/vnd-ms.dds` | Supported | 0.7.0 | Alias `image/vnd.ms-dds`. DXT1, DXT3 and DXT5 (BC1 to BC3) textures whose sides are multiples of 4; the top mip level only. |
| `image/avif` | Not planned | 0.7.0 | Not decoded: `isTypeSupported()` resolves `false`. |
| `info()` | Supported | 0.10.0 | Reads the full-resolution display size and EXIF orientation on a worker, before decoding any frame. Orientations 5 through 8 swap the width and height. The orientation is 1 when absent. A stream supplies its metadata once it ends. |
| `tracks` | Supported | 0.7.0 | Counting the frames starts on first access, on a worker. `frameCount` and `animated` are 0 and `false` until `ready` resolves. |
| `complete` | Supported | 0.7.0 | Whether all of the data is in: at once for bytes, at the end of a stream. |
| `close()` | Supported | 0.7.0 | Rejects every decode still waiting with `AbortError`, cancels a stream that is still being read and lets go of the data. |

## Examples

### Reserve space for a photo

```ts
import { ImageDecoder } from "skathi:image";

export async function aspectRatio(file: File): Promise<number> {
  const decoder = new ImageDecoder({ data: file.stream(), type: file.type });
  try {
    const { width, height } = await decoder.info();
    return width / height;
  } finally {
    decoder.close();
  }
}
```

### Every frame of a GIF

```ts
import { ImageDecoder, type Image } from "skathi:image";

const bytes = new Uint8Array(await (await fetch("spinner.gif")).arrayBuffer());
const decoder = new ImageDecoder({ data: bytes, type: "image/gif" });
await decoder.tracks.ready;
const frames: Image[] = [];
for (let i = 0; i < decoder.tracks.frameCount; i++) {
  frames.push((await decoder.decode({ frameIndex: i })).image);
}
decoder.close();
```

## Edge cases

- The constructor throws a `TypeError` without an init object, a type or data, or for empty data; `NotSupportedError` for a type not listed above; a `RangeError` for more than 256 MiB of bytes; and `InvalidStateError` for a freed `NativeBuffer`.
- `info()` rejects with `EncodingError` for unreadable headers or dimensions over the limits. A failed stream passes on its own error. Closing a pending request rejects it with `AbortError`, and calling `info()` on a closed decoder rejects with `InvalidStateError`.
- `decode()` rejects with `EncodingError` for a truncated or corrupt file, one that is not of its declared type, or one over the limits; with a `RangeError` for a `frameIndex` past the last frame or a `maxSide` of 0; with the stream's own error if the stream fails; and with `InvalidStateError` after `close()`.

## Types

### ImageDecodeOptions

```ts
export interface ImageDecodeOptions {
    /** 0 by default. */
    frameIndex?: number;
    /** Decodes a copy no larger than this on its longer side, keeping the aspect ratio. */
    maxSide?: number;
}
```

### ImageDecodeResult

```ts
export interface ImageDecodeResult {
    image: Image;
    complete: boolean;
}
```

### ImageDecoderInit

```ts
export interface ImageDecoderInit {
    /** The file's bytes, copied when the decoder is made; a stream is read to its end. */
    data: BufferSource | NativeBuffer | ReadableStream<Uint8Array>;
    /** The file's type, which picks the decoder: one of `ImageType`. */
    type: string;
}
```

### ImageInfo

```ts
export interface ImageInfo {
    /** Full-resolution display dimensions with the file's orientation applied. */
    readonly width: number;
    readonly height: number;
    /** EXIF orientation, or 1 when no orientation is specified. */
    readonly orientation: 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8;
}
```

### ImageTrack

```ts
export interface ImageTrack {
    /** 0 until `ready` resolves. */
    readonly frameCount: number;
    /** `false` until `ready` resolves. */
    readonly animated: boolean;
    /** Resolves once the frames are counted; rejects with `EncodingError` for a file that does not decode. */
    readonly ready: Promise<void>;
}
```

## Related

- [Image](image.md)
- [ImageEncoder](image-encoder.md)
