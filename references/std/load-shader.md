# loadShader()

> Puts a shader imported from a `.slang` file on a device: its module, layouts, bind groups by name, and the stages of its pass struct.

Source: https://skathi.land/std/load-shader/

- Kind: Function (skathi:gpu)
- Status in Skathi: Supported since 0.7.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. A browser has no such module, and an import of it fails there.
- In workers: A worker can import it. There `loadShader()` makes the shader's module and layouts on the worker's own device, and structs, writers, `GpuTimer`, `readBuffer()` and `readTexture()` work as on the page. A worker imports `.slang` files as the page does. [Workers](../guides/workers.md)
- Editions: Desktop only. [Editions](../guides/editions.md)

## Syntax

```ts
import { loadShader } from "skathi:gpu";
import shader from "./shaders/blur.slang";

loadShader(device: GPUDevice, shader: ShaderDescriptor): LoadedShader

readonly shader.key: string
readonly shader.revision?: string
readonly shader.entryPoints: { [name: string]: { stage: "vertex" | "fragment" | "compute"; workgroupSize?: [number, number, number] } }
readonly shader.structs: { [name: string]: Struct }
readonly shader.bindGroups: { [group: string]: string[] }
readonly shader.bufferStructs: { [group: string]: { [field: string]: string } }
readonly shader.pass:
  | { kind: "fullscreen"; group: string | null; vertex: string; fragment: string }
  | { kind: "compute"; group: string | null; entryPoint: string; workgroupSize: [number, number, number] }
  | null

readonly loaded.module: GPUShaderModule
readonly loaded.pipelineLayout: GPUPipelineLayout
readonly loaded.bindGroupLayouts: { [group: string]: GPUBindGroupLayout }
loaded.bindGroup(group: string, resources: { [field: string]: GPUBindingResource | GPUBuffer | StructWriter | GPUTlas | Iterable<GPUTextureView> | Iterable<GPUSampler> }, label?: string): GPUBindGroup

readonly loaded.vertex: { module: GPUShaderModule; entryPoint: string }   // IFullscreenPass
readonly loaded.fragment: { module: GPUShaderModule; entryPoint: string } // IFullscreenPass
readonly loaded.compute: { module: GPUShaderModule; entryPoint: string }  // IComputeKernel
loaded.dispatchSize(width: number, height?: number, depth?: number): [number, number, number] // IComputeKernel
```

## Behavior

- Importing a `.slang` file that declares `[SkShader]` entry points or a pass struct gives its descriptor: the entry points, the structs with the offsets the compiled shader uses (each with a `writer()`), and the fields of each bind group. `loadShader()` makes the module and layouts on a device; the build has compiled the shader already.
- The descriptor is the import's default export, and its only one. The build writes a `.slang.d.ts` beside the file that types it, so entry point names, group and field names and the writer each buffer takes are checked by TypeScript. `key` names the compiled set; `revision` is the hash of the source it was compiled from.
- Make pipelines with `layout: loaded.pipelineLayout`. A pipeline with that layout and both stages from `loaded.module` can run from the precompiled blobs of a built app; one with `layout: "auto"`, a stage from another module or pipeline `constants` runs from the WGSL. The [GPU shaders guide](../guides/gpu-shaders.md#when-a-pipeline-runs-from-wgsl) lists every case.
- A block of the same struct has the same layout in every shader, so a bind group made by one loaded shader can be set in the pipelines of another.
- A shader that uses a ray query, an array of textures or samplers, `half` values or another feature beyond core WebGPU needs a device created with that feature in `requiredFeatures`; the build lists what it needs, and `[SkFeature("…")]` on an entry point adds one the build cannot tell from the code, such as `float32-filterable`.
- `loadShader()` throws a `TypeError` for an argument that is not the import of a `.slang` file, for a shader that binds more groups than the device's `maxBindGroups`, or for a device created without a feature the shader needs (the message names it), `NotFoundError` when the app has no compiled set for it, `NotSupportedError` for a set compiled by an sk of another format or on a host built without WebGPU, and `DataError` for a damaged reflection. Under `sk dev`, `InvalidStateError` means the compiled set and the JS that imported it do not match, as when a save lands while the app loads; the app reloads with the new import, or the message says what to save.
- `bindGroup()` takes a group by its name in the shader and its resources by field name. A bare `GPUBuffer` binds whole, or the size of its type where the binding takes a dynamic offset; `{ buffer, offset, size }` binds a range. A `RaytracingAccelerationStructure` field takes a `GPUTlas`, and an array field of textures or samplers an array of views or samplers, as many as the array declares; on a device created with `wgpu-partially-bound-binding-array`, at least one and at most that many.
- Where a buffer holds a struct (a block's plain data, a `ConstantBuffer<T>` or a structured buffer of structs, as `bufferStructs` lists them), `bindGroup()` also takes a writer of that struct: it binds the writer's `gpuBuffer(device)` and sends the writer's bytes first. Later writes go to the GPU with `writer.upload(device)`; the bind group stays as it is. TypeScript accepts a writer only of the struct the field holds.
- `pass` is the file's `IFullscreenPass` or `IComputeKernel` struct, or `null`. Its `group` is the bind group of the struct's fields, named after the struct in lower camel case (`Bloom` is `bloom`), and `null` for a struct without fields. The build writes the entry points it names.
- For an `IFullscreenPass`, `vertex` and `fragment` are the stages of a render pipeline: spread `fragment` and add `targets`. The vertex stage needs no vertex buffers; draw 3 vertices.
- For an `IComputeKernel`, `compute` is the stage of a compute pipeline, and `dispatchSize()` gives the workgroup counts that cover a grid of `width` x `height` x `depth` cells, for `dispatchWorkgroups(...counts)`. Each count is the size divided by the workgroup size, rounded up; `height` and `depth` default to 1. A fractional size rounds up as well, a size of 0 gives 0 workgroups, and a negative or non-finite size throws a `TypeError`.
- A stage or `dispatchSize()` is only there when the file has that kind of pass struct.

## Examples

### A compute kernel over an image-sized grid

```ts
import { loadShader } from "skathi:gpu";
import life from "./shaders/life.slang";

declare const device: GPUDevice;
declare const cells: { from: GPUBuffer; to: GPUBuffer };

const shader = loadShader(device, life);
const params = life.structs.Life.writer().set("size", [640, 360]);
const pipeline = device.createComputePipeline({ layout: shader.pipelineLayout, compute: shader.compute });
const group = shader.bindGroup("life", { life: params, from: cells.from, to: cells.to });

const encoder = device.createCommandEncoder();
const pass = encoder.beginComputePass();
pass.setPipeline(pipeline);
pass.setBindGroup(0, group);
pass.dispatchWorkgroups(...shader.dispatchSize(640, 360)); // [80, 45, 1] for [SkWorkgroup(8, 8)]
pass.end();
device.queue.submit([encoder.finish()]);
```

### A fullscreen pass, its parameters changed each frame

```ts
import { loadShader } from "skathi:gpu";
import grade from "./shaders/grade.slang";

declare const device: GPUDevice;
declare const source: GPUTextureView;
declare const target: GPUTextureView;

const shader = loadShader(device, grade);
const params = grade.structs.Grade.writer(); // starts from the [SkDefault]s
const pipeline = device.createRenderPipeline({
  layout: shader.pipelineLayout,
  vertex: shader.vertex,
  fragment: { ...shader.fragment, targets: [{ format: "rgba8unorm" }] },
});
const group = shader.bindGroup("grade", { grade: params, source, nearest: device.createSampler() });

function frame(gain: number) {
  params.set("gain", gain).upload(device);
  const encoder = device.createCommandEncoder();
  const pass = encoder.beginRenderPass({ colorAttachments: [{ view: target, loadOp: "clear", storeOp: "store" }] });
  pass.setPipeline(pipeline);
  pass.setBindGroup(0, group);
  pass.draw(3);
  pass.end();
  device.queue.submit([encoder.finish()]);
}
```

## Types

### EntryPointInfo

```ts
export interface EntryPointInfo {
    readonly stage: ShaderStage;
    readonly workgroupSize?: readonly [
        number,
        number,
        number
    ];
}
```

### LoadedShaderSet

A shader set on a device: `loadShader()` makes one.

```ts
export interface LoadedShaderSet<D extends ShaderDescriptor = ShaderDescriptor> {
    readonly module: GPUShaderModule;
    readonly pipelineLayout: GPUPipelineLayout;
    readonly bindGroupLayouts: {
        readonly [K in keyof D["bindGroups"]]: GPUBindGroupLayout;
    };
    /**
     * A bind group of the group `name`, its resources by field name. A bare GPUBuffer binds whole, or the size of
     * its declared type where the binding takes a dynamic offset; `{ buffer, offset, size }` binds a range. A writer
     * of the struct a buffer holds binds its `gpuBuffer(device)`, its bytes sent first; send later writes with
     * `upload(device)`.
     */
    bindGroup<K extends keyof D["bindGroups"] & string>(name: K, resources: {
        readonly [F in GroupFields<D, K>]: GroupResource<D, K, F>;
    }, label?: string): GPUBindGroup;
}
```

### NativeBinding

A binding that takes more than a `GPUBindingResource`: an acceleration structure, or an array of textures or samplers.

```ts
export type NativeBinding = "tlas" | "textures" | "samplers";
```

### PassInfo

```ts
export type PassInfo = FullscreenPassInfo | ComputeKernelInfo;
```

## Related

- [Struct](struct-class.md)
- [StructWriter](struct-writer.md)
