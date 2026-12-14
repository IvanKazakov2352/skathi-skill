# readTexture()

> Copies the texels of a texture, or of a region of it, from the GPU to memory.

Source: https://skathi.land/std/read-texture/

- Kind: Function (skathi:gpu)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `loadShader()` makes the shader's module and layouts on the worker's own device, and structs, writers, `GpuTimer`, `readBuffer()` and `readTexture()` work as on the page. A worker imports `.slang` files as the page does. [Workers](../guides/workers.md)
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import { readTexture } from "skathi:gpu";

readTexture(
  device: GPUDevice,
  texture: GPUTexture,
  options?: {
    mipLevel?: number;
    origin?: { x?: number; y?: number; z?: number };
    size?: { width: number; height: number };
  },
): Promise<{ data: Uint8Array; width: number; height: number; bytesPerRow: number; format: GPUTextureFormat }>
```

## Behavior

- The texture needs the `COPY_SRC` usage.
- `data` holds the rows one after another, `bytesPerRow` apart, in the texture's own format. A GPU copy puts each row at a multiple of 256 bytes; `readTexture()` takes that padding out.
- With no options it reads the whole first mip level. `origin` and `size` pick a region, and `origin.z` an array layer.
- It reads the uncompressed colour formats of 8, 16 and 32 bits to a channel, the packed `rgb10a2unorm`, `rg11b10ufloat` and `rgb9e5ufloat`, and `depth32float` and `depth16unorm`. Another format throws a `TypeError`.
- The copy is submitted on its own, after the commands the app has already submitted. Commands still in an encoder that is not submitted are not in the picture.

## Examples

### Save what a render target holds

```ts
import { readTexture } from "skathi:gpu";

declare const device: GPUDevice;
declare const target: GPUTexture; // rgba8unorm, RENDER_ATTACHMENT | COPY_SRC

export async function snapshot(): Promise<ImageData> {
  const { data, width, height } = await readTexture(device, target);
  return new ImageData(new Uint8ClampedArray(data.buffer), width, height);
}
```

## Types

### ReadTextureOptions

```ts
export interface ReadTextureOptions {
    mipLevel?: number;
    /** The first texel and the size of the region; the whole level by default. */
    origin?: {
        x?: number;
        y?: number;
        z?: number;
    };
    size?: {
        width: number;
        height: number;
    };
}
```

### TexturePixels

```ts
export interface TexturePixels {
    /** The rows one after another, without the padding a GPU copy puts between them. */
    data: Uint8Array;
    width: number;
    height: number;
    bytesPerRow: number;
    format: GPUTextureFormat;
}
```

## Related

- [readBuffer()](read-buffer.md)
- [GpuTimer](gpu-timer.md)
