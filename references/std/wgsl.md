# wgsl

> The WGSL types a struct field can have, each with its size and alignment in a buffer.

Source: https://skathi.land/std/wgsl/

- Kind: Object (skathi:gpu)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `loadShader()` makes the shader's module and layouts on the worker's own device, and structs, writers, `GpuTimer`, `readBuffer()` and `readTexture()` work as on the page. A worker imports `.slang` files as the page does. [Workers](../guides/workers.md)
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import { wgsl } from "skathi:gpu";

wgsl.f32, wgsl.u32, wgsl.i32, wgsl.f16: WgslType
wgsl.vec2(scalar: WgslType): WgslType
wgsl.vec3(scalar: WgslType): WgslType
wgsl.vec4(scalar: WgslType): WgslType
wgsl.mat2x2f, wgsl.mat3x3f, wgsl.mat4x4f: WgslType
wgsl.unorm8x2, wgsl.unorm8x4, wgsl.snorm8x2, wgsl.snorm8x4: WgslType
wgsl.unorm16x2, wgsl.unorm16x4, wgsl.snorm16x2, wgsl.snorm16x4: WgslType
wgsl.atomic(scalar: WgslType): WgslType
wgsl.array(element: WgslType | Struct, count?: number): WgslType

readonly type.wgsl: string
readonly type.size: number
readonly type.align: number
readonly type.vertexFormat: string | null
```

## Behavior

- A type is a value: `wgsl.vec3(wgsl.f32)` is the same object every time, and `type.wgsl` is its spelling in a shader, `vec3<f32>`.
- `size` and `align` are in bytes, as the WGSL specification gives them. A `vec3<f32>` takes 12 bytes and is aligned to 16; a `mat3x3<f32>` takes 48, three columns of 16.
- `wgsl.array(element, count)` is `array<T, N>`. Its elements stand a stride apart: the element's size rounded up to its alignment.
- `wgsl.array(element)` with no count is a runtime-sized array. It can only be the last field of a `"storage"` struct.
- `wgsl.atomic()` takes `wgsl.u32` or `wgsl.i32`.
- `wgsl.f16` needs `enable f16;` in the shader and the `shader-f16` feature on the device.
- `vertexFormat` is the `GPUVertexFormat` of a vertex attribute of the type, or `null` when the type cannot be one.
- The normalized types are vertex attributes only: the buffer holds 8- or 16-bit integers and the shader sees `vec2<f32>` or `vec4<f32>`, from 0 to 1 for `unorm` and from -1 to 1 for `snorm`. `wgsl.unorm8x4` holds a colour in 4 bytes instead of 16. A `"uniform"` or `"storage"` struct and an array refuse them.
- There is no `bool`: WGSL does not allow one in a buffer. Use `wgsl.u32`.

## Examples

### Sizes and alignments

```ts
import { wgsl } from "skathi:gpu";

const vec3f = wgsl.vec3(wgsl.f32);
vec3f.wgsl; // "vec3<f32>"
vec3f.size; // 12
vec3f.align; // 16
vec3f.vertexFormat; // "float32x3"

wgsl.mat3x3f.size; // 48
wgsl.array(wgsl.vec4(wgsl.f32), 8).size; // 128
```

## Types

### VertexFormat

```ts
export type VertexFormat = "float32" | "float32x2" | "float32x3" | "float32x4" | "uint32" | "uint32x2" | "uint32x3" | "uint32x4" | "sint32" | "sint32x2" | "sint32x3" | "sint32x4" | "float16x2" | "float16x4" | NormalizedFormat;
```

## Related

- [struct()](struct.md)
- [Struct](struct-class.md)
- [StructWriter](struct-writer.md)
