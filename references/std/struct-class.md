# Struct

> A declared struct: its size, the offsets of its fields, its WGSL text, a vertex layout and writers.

Source: https://skathi.land/std/struct-class/

- Kind: Class (skathi:gpu)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `loadShader()` makes the shader's module and layouts on the worker's own device, and structs, writers, `GpuTimer`, `readBuffer()` and `readTexture()` work as on the page. A worker imports `.slang` files as the page does. [Workers](../guides/workers.md)
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import { struct } from "skathi:gpu";

readonly struct.name: string
readonly struct.layout: "uniform" | "storage" | "vertex"
readonly struct.size: number
readonly struct.align: number
readonly struct.offsets: { [field: string]: number }
readonly struct.fields: Record<string, WgslType | Struct>
readonly struct.hints: { [field: string]: { default?: number[]; range?: [number, number]; color?: true } }

struct.sizeOf(elements: number): number
struct.toWGSL(): string
struct.vertexLayout(locations?: { [field: string]: number }, stepMode?: "vertex" | "instance"): GPUVertexBufferLayout
struct.writer(target?: ArrayBuffer | ArrayBufferView | NativeBuffer, options?: { count?: number; byteOffset?: number; elements?: number }): StructWriter
```

## Behavior

- A struct is made by [`struct()`](struct.md) and is immutable.
- `size` is in bytes with the padding at the end, so it is also the distance between two structs in an array. `offsets` gives each field's first byte.
- `toWGSL()` gives the declaration to paste into a shader, with the structs it holds declared first. The layout in JS and in the shader come from the same description, so they cannot drift apart.
- `vertexLayout()` gives a `GPUVertexBufferLayout` for a render pipeline: `arrayStride` is the struct's size, and each field named in `locations` becomes an attribute at that shader location. A field that cannot be an attribute throws a `TypeError`.
- A `[SkVertex]` struct imported from a `.slang` file knows the locations of the entry point that takes it, and `[SkInstance]` its step mode, so its `vertexLayout()` needs neither. Arguments given still win. A struct from `struct()` without `locations` throws a `TypeError`.
- `writer()` with no target makes a buffer for one struct, or for `count` of them. With a target it writes into that buffer, from `byteOffset`, which must be a multiple of 4; `count` defaults to as many structs as fit. A [`NativeBuffer`](native-buffer.md) target that is freed throws `InvalidStateError`; once it is freed later, the writer's writes go nowhere.
- For a struct that ends in a runtime-sized array, `size` counts no elements and `sizeOf(n)` gives the size with `n`. A writer over a target takes the array's length from the room there is; a writer with a buffer of its own takes it from `elements`.
- `hints` holds what a struct imported from a `.slang` file says of its fields with `[SkDefault]`, `[SkRange]` and `[SkColor]`: `default` has one number per component, `range` the low and high ends, `color` is `true` for a straight-alpha RGB or RGBA colour. A struct from `struct()` has none.
- A writer with a buffer of its own starts from the struct's `[SkDefault]` values, in nested structs and arrays of structs too; every other field starts at zero. A writer over a target leaves the target's bytes as they are.

## Examples

### One description for the shader and the buffer

```ts
import { struct, wgsl } from "skathi:gpu";

declare const device: GPUDevice;

const Params = struct("Params", {
  tint: wgsl.vec3(wgsl.f32),
  time: wgsl.f32,
});

const module = device.createShaderModule({
  code: `${Params.toWGSL()}
@group(0) @binding(0) var<uniform> params: Params;
// ...`,
});

const buffer = device.createBuffer({
  size: Params.size,
  usage: GPUBufferUsage.UNIFORM | GPUBufferUsage.COPY_DST,
});
const writer = Params.writer();

export function frame(seconds: number): void {
  writer.set("tint", [1, 0.5, 0.25]).set("time", seconds);
  device.queue.writeBuffer(buffer, 0, writer.buffer);
}
```

### A vertex buffer layout

```ts
import { struct, wgsl } from "skathi:gpu";

const Instance = struct(
  "Instance",
  { offset: wgsl.vec2(wgsl.f32), color: wgsl.vec4(wgsl.f32) },
  { layout: "vertex" },
);

export const instances = Instance.vertexLayout({ offset: 2, color: 3 }, "instance");
// { arrayStride: 24, stepMode: "instance", attributes: [
//   { format: "float32x2", offset: 0, shaderLocation: 2 },
//   { format: "float32x4", offset: 8, shaderLocation: 3 } ] }
```

## Types

### FieldHint

What `[SkDefault]`, `[SkRange]` and `[SkColor]` say of a field of a shader's struct.

```ts
export interface FieldHint {
    /** One number per component. */
    readonly default?: readonly number[];
    readonly range?: readonly [
        number,
        number
    ];
    readonly color?: true;
}
```

### StructLayout

```ts
export type StructLayout = "uniform" | "storage" | "vertex";
```

### VertexBufferLayout

Assignable to WebGPU's `GPUVertexBufferLayout`.

```ts
export interface VertexBufferLayout {
    arrayStride: number;
    stepMode: "vertex" | "instance";
    attributes: {
        format: VertexFormat;
        offset: number;
        shaderLocation: number;
    }[];
}
```

### WriterOptions

```ts
export interface WriterOptions {
    /** How many structs lie one after another in the target. Default: as many as fit, or 1 in a new buffer. */
    count?: number;
    /** Where the first struct starts in the target, in bytes. */
    byteOffset?: number;
    /** For a struct that ends in a runtime-sized array: its length in a new buffer. */
    elements?: number;
}
```

## Related

- [struct()](struct.md)
- [StructWriter](struct-writer.md)
- [wgsl](wgsl.md)
