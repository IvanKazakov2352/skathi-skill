# readBuffer()

> Copies a range of a GPU buffer to memory.

Source: https://skathi.land/std/read-buffer/

- Kind: Function (skathi:gpu)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `loadShader()` makes the shader's module and layouts on the worker's own device, and structs, writers, `GpuTimer`, `readBuffer()` and `readTexture()` work as on the page. A worker imports `.slang` files as the page does. [Workers](../guides/workers.md)
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import { readBuffer } from "skathi:gpu";

readBuffer(device: GPUDevice, buffer: GPUBuffer, byteOffset?: number, byteLength?: number): Promise<ArrayBuffer>
```

## Behavior

- The buffer needs the `COPY_SRC` usage. It does not need `MAP_READ`: the bytes go through a staging buffer, so this reads a storage or a uniform buffer.
- With no range it reads the whole buffer. `byteOffset` must be a multiple of 4.
- The result is a copy the app owns. Wrap it in a typed array, or hand it to a struct's `writer()` to change fields in place.

## Examples

### Read what a compute shader wrote

```ts
import { readBuffer } from "skathi:gpu";

declare const device: GPUDevice;
declare const histogram: GPUBuffer; // STORAGE | COPY_SRC, 256 u32 counts

export async function counts(): Promise<Uint32Array> {
  return new Uint32Array(await readBuffer(device, histogram));
}
```

## Related

- [readTexture()](read-texture.md)
- [StructWriter](struct-writer.md)
