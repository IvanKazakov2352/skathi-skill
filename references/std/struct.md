# struct()

> Declares a WGSL struct and computes where each field lies in a buffer.

Source: https://skathi.land/std/struct/

- Kind: Function (skathi:gpu)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `loadShader()` makes the shader's module and layouts on the worker's own device, and structs, writers, `GpuTimer`, `readBuffer()` and `readTexture()` work as on the page. A worker imports `.slang` files as the page does. [Workers](../guides/workers.md)
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import { struct } from "skathi:gpu";

struct(
  name: string,
  fields: Record<string, WgslType | Struct>,
  options?: { layout?: "uniform" | "storage" | "vertex" },
): Struct
```

## Behavior

- The fields lie in the order of the object's keys. A field is a [`wgsl`](wgsl.md) type or another struct.
- `"uniform"`, the default, follows the rules of a uniform buffer, and a struct declared with it is valid in a storage buffer too. `"storage"` allows what only a storage buffer does. `"vertex"` packs the fields for a vertex buffer.
- In a `"uniform"` struct a field that is a struct or an array is aligned to 16 bytes, and the declaration `toWGSL()` writes says so with `@align` and `@size`, so the shader agrees.
- A `"uniform"` struct refuses what a uniform buffer cannot hold, and the error says the way out: an array whose elements do not take a multiple of 16 bytes, a runtime-sized array, a struct declared with another layout.
- A `"vertex"` struct holds scalars, vectors and the normalized types only. Each lies right after the one before, at a multiple of its component size, and the struct's size, the stride, is rounded up to 4.
- `struct()` throws a `TypeError` for a field that is not a type, a name WGSL does not accept, or a struct with no fields.

## Examples

### A uniform block

```ts
import { struct, wgsl } from "skathi:gpu";

const Light = struct("Light", {
  position: wgsl.vec3(wgsl.f32),
  power: wgsl.f32,
});

const Scene = struct("Scene", {
  viewProjection: wgsl.mat4x4f,
  normal: wgsl.mat3x3f,
  time: wgsl.f32,
  lights: wgsl.array(Light, 4),
});

Scene.size; // 192
Scene.offsets; // { viewProjection: 0, normal: 64, time: 112, lights: 128 }
```

### A packed vertex

```ts
import { struct, wgsl } from "skathi:gpu";

const Vertex = struct(
  "Vertex",
  {
    position: wgsl.vec3(wgsl.f32),
    uv: wgsl.vec2(wgsl.f16),
    color: wgsl.unorm8x4,
  },
  { layout: "vertex" },
);

Vertex.size; // 20
Vertex.offsets; // { position: 0, uv: 12, color: 16 }
Vertex.vertexLayout({ color: 2 }).attributes; // [{ format: "unorm8x4", offset: 16, shaderLocation: 2 }]
```

## Types

### StructLayout

```ts
export type StructLayout = "uniform" | "storage" | "vertex";
```

## Related

- [wgsl](wgsl.md)
- [Struct](struct-class.md)
- [StructWriter](struct-writer.md)
