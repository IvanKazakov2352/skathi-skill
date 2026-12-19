# Image

> Writable pixels in native memory, available to JavaScript without a copy.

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

new Image(width: number, height: number)
Image.fromPixels(width: number, height: number, data: BufferSource | NativeBuffer): Image
Image.wrap(data: BufferSource | NativeBuffer, layout: {
  width: number, height: number, bytesPerRow?: number, format?: "rgba8" | "bgra8"
}): Image

readonly image.width: number
readonly image.height: number
readonly image.bytesPerRow: number
readonly image.format: "rgba8" | "bgra8"
readonly image.pixels: Uint8Array
image.blit(source: Image, rect: { sx: number, sy: number, sw: number, sh: number, dx: number, dy: number }): void
image.crop(x: number, y: number, width: number, height: number): Promise<Image>
image.resize(width: number, height: number, options?: { filter?: "nearest" | "linear" | "lanczos3" }): Promise<Image>
image.toNativeBuffer(): NativeBuffer
image.toImageBitmap(): ImageBitmap
image.close(): void
```

## Behavior

- While a crop, resize or encode is reading an image, previous pixel views detach. Accessing `pixels`, blitting in either direction, cropping or transferring ownership fails with `InvalidStateError`. Read `pixels` again after all readers finish.
- `pixels.buffer.transfer()` moves the memory out and closes the image. A wrapped NativeBuffer stays detached in this case.
- The codecs are the same Rust code on every platform, so a file decodes to the same pixels on Windows, macOS and Linux.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `new Image(width, height)` | Supported | 0.7.0 | Allocates transparent black RGBA8 pixels. Import `Image` from `skathi:image` to distinguish it from the global HTML image constructor. |
| `Image.fromPixels()` | Supported | 0.7.0 | Copies tightly packed RGBA8 bytes. The caller keeps the original buffer. |
| `Image.wrap()` | Supported | 0.7.0 | Wraps a fixed ArrayBuffer or NativeBuffer without copying. A view selects its byte range. All old views detach. A NativeBuffer, including one from an Arena, reads as freed until the image closes. |
| `pixels` | Supported | 0.7.0 | A writable view in row order with straight alpha. The first byte of pixel (x, y) is at `y * image.bytesPerRow + x * 4`. The default stride is `width * 4`. Wrapped BGRA8 data keeps its original order and padding. |
| `blit(source, rect)` | Supported | 0.7.0 | Copies the rectangle at (sx, sy) of size sw × sh to (dx, dy), clipping both ends without blending or scaling. Overlap within one image is safe. |
| `crop(x, y, width, height)` | Supported | 0.7.0 | Copies the intersection on a worker and returns a separate, tightly packed RGBA8 image. A completely disjoint rectangle returns an empty, closed image. |
| `resize(width, height, options)` | Supported | 0.7.0 | Enlarges or reduces either dimension on a worker. Choose `nearest` for exact pixel colours or `linear` for smooth interpolation. The default is `lanczos3`. Both smooth filters weight colours by alpha. |
| `toNativeBuffer()` | Supported | 0.7.0 | Closes the image and returns its storage, including padding, without copying. A whole NativeBuffer returns to its original owner. Transferring a subview creates a new NativeBuffer for that range and leaves the original detached. |
| `toImageBitmap()` | Supported | 0.7.0 | Closes the image and returns a bitmap for `drawImage()` or WebGPU. Padded rows and BGRA8 are converted automatically. Unavailable in isolates. |
| `close()` | Supported | 0.7.0 | Detaches `pixels` and releases the storage. A wrapped NativeBuffer gets its full allocation back after the last worker finishes, unless you freed it or reset its Arena. Read `buffer` again to get the new view. Width and height become zero. |

## Examples

### Enlarge a tile from a sprite sheet

```ts
import { Image } from "skathi:image";

const sheet = Image.wrap(readback, { width: 48, height: 32, bytesPerRow: 256 });
const tile = await sheet.crop(16, 0, 16, 16);
sheet.close();
const preview = await tile.resize(128, 128, { filter: "nearest" });
tile.close();
const bytes = preview.toNativeBuffer();
```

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

- Use positive integer dimensions up to 16,384 per side and 67,108,864 pixels in total. Isolates allow up to 4,096 per side within their memory budget. Invalid sizes and nonpositive rectangle sizes give `RangeError`.
- A stride below `width * 4` or a buffer shorter than `bytesPerRow * (height - 1) + width * 4` gives `RangeError`. Shared, resizable and pinned buffers cannot be transferred.
- Operations on a closed image fail with `InvalidStateError`.

## Types

### ImageBlit

```ts
export interface ImageBlit {
    sx: number;
    sy: number;
    sw: number;
    sh: number;
    dx: number;
    dy: number;
}
```

### ImageLayout

```ts
export interface ImageLayout {
    width: number;
    height: number;
    bytesPerRow?: number;
    format?: "rgba8" | "bgra8";
}
```

## Related

- [ImageDecoder](image-decoder.md)
- [ImageEncoder](image-encoder.md)
- [NativeBuffer](native-buffer.md)
