# WebGPU

> Renders and computes on the GPU.

Source: https://skathi.land/web-platform/webgpu/

- Kind: API (Graphics and media)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- Editions: Desktop only. [Editions](../guides/editions.md)
- MDN: https://developer.mozilla.org/docs/Web/API/GPU

## Behavior

- The runtime includes the official `@webgpu/types` declarations. Read `adapter.features` to discover this GPU's capabilities and pass the features your shader needs in `requiredFeatures`.
- Windows (DirectX 12), macOS (Metal) and Linux (Vulkan) can report `depth-clip-control`, `depth32float-stencil8`, `texture-compression-bc`, `texture-compression-bc-sliced-3d`, `timestamp-query`, `indirect-first-instance`, `shader-f16`, `rg11b10ufloat-renderable`, `bgra8unorm-storage`, `float32-filterable`, `float32-blendable`, `dual-source-blending`, `primitive-index`, `subgroups` and `texture-component-swizzle`. Availability depends on the GPU and driver.
- On Windows, `shader-f16`, `subgroups` and the native features that need shader model 6 are offered only when WGSL compiles with DXC: with a `dxcompiler.dll` beside the exe, or under `sk dev`. By default WGSL compiles with FXC at shader model 5.1. `"windows": { "shaderModel": "6.5" }` in sk.config.json offers the features up to that shader model without a DXC, for apps whose shaders are precompiled. See [Shader models on Windows](../guides/gpu-shaders.md#shader-models-on-windows).
- Metal and Vulkan can additionally report `texture-compression-etc2`, `texture-compression-astc`, `texture-compression-astc-sliced-3d` and `clip-distances`. Either sliced-3D feature also enables its base compression feature.
- `createShaderModule()` runs WGSL the app has as a string: shaders made at run time, code from the web, experiments. Each pipeline compiles its WGSL when it is created; its layout is `"auto"` or written by hand, and so are the struct offsets of its buffers. For the shaders an app ships, write them in Slang and import them: the build checks them and derives the bind groups and struct layouts, [`loadShader()`](../std/load-shader.md) binds by name, and a published app can create the pipelines from precompiled blobs. See [GPU shaders](../guides/gpu-shaders.md).
- A [worker](../guides/workers.md#webgpu-in-a-worker) has `navigator.gpu` with everything that needs no window: adapters, devices, buffers and mapping, compute and render passes to textures, render bundles, query sets and imported `.slang` shaders. Its `requestDevice()` gets a device of its own on the page's adapter, with its own queue, errors and loss; results reach the page as a transferred `ArrayBuffer` or `ImageBitmap`.

## Values

| Value | Status | Since | Notes |
| --- | --- | --- | --- |
| `createRenderBundleEncoder()` | Supported | 0.5.0 | With `executeBundles()`. A bundle replays the same draws as the pass would, and can be executed again in later passes. |
| `createQuerySet()` | Supported | 0.5.0 | Occlusion queries (`occlusionQuerySet`, `beginOcclusionQuery()`, `endOcclusionQuery()`) and timestamp queries (`timestampWrites` on render and compute passes), read with `resolveQuerySet()`. |
| `timestamp-query` | Supported | 0.5.0 | An optional feature: request it in `requiredFeatures`. Timestamps are in nanoseconds. |
| `Hardware-backed optional features` | Supported | 0.9.0 | Read `adapter.features` and pass the capabilities you need in `requiredFeatures`. `device.features` includes the core feature, the requested features and their dependencies. An unsupported requirement rejects the device request. Through 0.8.5 the adapter offers only the core feature and, where available, `timestamp-query`. |
| `importExternalTexture()` | Partial | 0.9.0 | DirectX 12 and Metal bind an HTML video element or VideoFrame to a WGSL `texture_external`. A video element import lasts through the current task. A VideoFrame import stays valid until the frame closes. |
| `copyExternalImageToTexture() with video` | Supported | 0.9.0 | Video elements and VideoFrames support source rectangles, flipY and destination mip and layer selection. Windows uses a GPU copy between compatible decoder and device, macOS wraps IOSurface-backed decoder buffers, and Linux uploads GStreamer's BGRA frames. |
| `VideoFrame` | Partial | 0.9.0 | Capture a video element or an image, or construct a frame from packed RGBA, RGBX, BGRA or BGRX bytes. A frame retains its picture across playback and seeks. Times are in microseconds. Clones close independently. |
| `drawIndirect()` | Supported | 0.5.0 | With `drawIndexedIndirect()`, on render passes and render bundle encoders. |
| `createRenderPipelineAsync()` | Supported | 0.5.0 | With `createComputePipelineAsync()`. The pipeline is created off the JS thread; a bad shader or descriptor rejects with a `GPUPipelineError` whose `reason` is `validation` or `internal`. |
| `pushDebugGroup()` | Supported | 0.5.0 | With `popDebugGroup()` and `insertDebugMarker()` on command encoders, passes and render bundle encoders. Unbalanced groups are validation errors. A bundle's groups are checked but not recorded. |
| `setImmediates()` | Partial | 0.5.0 | Immediate data for `var<immediate>`, sized by the pipeline layout's `immediateSize`. `limits.maxImmediateSize` is 64 unless requested higher, up to the adapter's. On Windows the `var<immediate>` must be a struct: wgpu's HLSL output rejects other types, and pipeline creation fails with an internal error. |
| `label` | Supported | 0.5.0 | Every object has a readable, writable `label`, starting as the descriptor's. |
| `onuncapturederror` | Supported | 0.5.0 | The same events as `addEventListener("uncapturederror", …)`. An error that no listener cancels with `preventDefault()` is printed as a console warning, once per message. |
| `device.adapterInfo` | Supported | 0.5.0 | With `subgroups` enabled, the device reports the adapter's subgroup size range. The default range is 4 to 128. |
| `navigator.gpu.wgslLanguageFeatures` | Supported | 0.5.0 | The WGSL language extensions the shader compiler implements: `readonly_and_readwrite_storage_textures`, `packed_4x8_integer_dot_product`, `pointer_composite_access`, `immediate_address_space` and `texture_and_sampler_let`. |
| `textureBindingViewDimension` | Supported | 0.5.0 | `createTexture()` accepts it. A texture reads `undefined` on a `core-features-and-limits` device, which Windows, macOS and Linux provide on GPUs that meet WebGPU's defaults. |
| `texture-component-swizzle` | Supported | 0.12.0 | An optional feature: request it in `requiredFeatures`, then pass `swizzle` (four of `r`, `g`, `b`, `a`, `0`, `1`) to `createView()`. A swizzled view cannot be a storage binding or a render attachment. |
| `GPUTextureUsage.TRANSIENT_ATTACHMENT` | Supported | 0.5.0 |  |
| `maxBindGroupsPlusVertexBuffers` | Supported | 0.5.0 | With `maxImmediateSize` and the per-stage `maxStorageBuffersInVertexStage`, `maxStorageBuffersInFragmentStage`, `maxStorageTexturesInVertexStage` and `maxStorageTexturesInFragmentStage`. A device raises the per-shader-stage limits to the largest requested per-stage value, and the per-stage limits to match. |
| `wgpu native features` | Supported | 0.12.0 | Beyond the standard names, `adapter.features` lists the native features of wgpu, the GPU library under WebGPU, as `wgpu-…` names, plus `immediates`. Request one in `requiredFeatures` like any other; a feature that needs another brings it along. A member, enum value or method that belongs to a feature is a `TypeError` on a device without it. The runtime types declare all of them. Availability depends on the GPU and driver. |
| `Native texture formats and copies` | Supported | 0.12.0 | `wgpu-texture-format-16-bit-norm` adds `r16unorm`, `r16snorm`, `rg16unorm`, `rg16snorm`, `rgba16unorm` and `rgba16snorm`. `wgpu-texture-format-nv12` and `wgpu-texture-format-p010` add the two-plane video formats: 2D, one mip level, each plane written with `writeTexture()` or a copy that names `aspect: "plane-0"` or `"plane-1"`, and read through a view with that aspect. A native format or a plane aspect on a device without its feature throws a `TypeError`, as WebGPU does for its own optional formats. `wgpu-texture-adapter-specific-format-features` gives each format what this GPU allows instead of the WebGPU minimum. `wgpu-unrestricted-bytes-per-row` lifts the 256-byte row alignment of buffer–texture copies. `wgpu-texture-atomic` adds the `"atomic"` storage access for `r32uint` and `r32sint` (WGSL `textureAtomicAdd` and the rest), and `wgpu-texture-int64-atomic` the `r64uint` format. |
| `Native shader features` | Supported | 0.12.0 | `wgpu-shader-i16` (`enable wgpu_int16;`), `wgpu-shader-int64` (`i64`, `u64`), `wgpu-shader-int64-atomic-min-max` and `wgpu-shader-int64-atomic-all-ops` (64-bit atomics on storage buffers), `wgpu-shader-barycentrics` (`@builtin(barycentric)`), `wgpu-shader-per-vertex` (`enable wgpu_per_vertex;`, `@interpolate(per_vertex)`), `wgpu-shader-early-depth-test` (`@early_depth_test(force)`), `wgpu-memory-decoration-coherent` (`@coherent` storage), `wgpu-vertex-writable-storage` (storage writes in vertex shaders) and `wgpu-mappable-primary-buffers` (`MAP_READ` or `MAP_WRITE` together with other usages). |
| `Native pipeline and sampler options` | Supported | 0.12.0 | `wgpu-polygon-mode-line` adds `primitive.polygonMode: "line"`, and `wgpu-conservative-rasterization` `primitive.conservative: true`. `wgpu-address-mode-clamp-to-border` adds the `"clamp-to-border"` address mode with a sampler `borderColor` of `"transparent-black"`, `"opaque-black"` or `"opaque-white"`; `wgpu-address-mode-clamp-to-zero` adds `borderColor: "zero"`. `wgpu-multiview` adds `multiviewMask` to render pipelines, passes and bundle encoders, one bit per array layer, and WGSL `@builtin(view_index)`; `wgpu-selective-multiview` allows masks that skip layers. A mask that names a view at or above `maxMultiviewViewCount` throws a `TypeError`. |
| `Native commands` | Supported | 0.12.0 | `wgpu-clear-texture` adds `encoder.clearTexture(texture, range)`. `wgpu-timestamp-query-inside-encoders` adds `encoder.writeTimestamp(querySet, index)`, and `wgpu-timestamp-query-inside-passes` the same method on compute and render passes. `wgpu-multi-draw-indirect-count` adds `multiDrawIndirectCount()` and `multiDrawIndexedIndirectCount()` to render passes: the draw count comes from a GPU buffer, up to `maxCount`, at a `countOffset` that is a multiple of 4. Each method throws a `TypeError` on a device without its feature, and a `clearTexture()` range outside the texture is a validation error. |
| `Binding arrays` | Supported | 0.12.0 | `wgpu-texture-binding-array` lets a texture or sampler layout entry take a `count`, `wgpu-storage-resource-binding-array` with it a storage texture entry, and a bind group entry then takes an array of texture views or of samplers; `count` on a buffer or external texture entry is a `TypeError`. WGSL declares `binding_array<T, N>` after `enable wgpu_binding_array;`. Indexing with a value that differs between invocations needs `wgpu-sampled-texture-and-storage-buffer-array-non-uniform-indexing` or `wgpu-storage-texture-array-non-uniform-indexing`, and an array with unbound tail elements `wgpu-partially-bound-binding-array`. The limits are `maxBindingArrayElementsPerShaderStage` and `maxBindingArraySamplerElementsPerShaderStage`. |
| `Ray queries` | Supported | 0.12.0 | `wgpu-ray-query` adds `device.createBlas()` and `device.createTlas()`, `tlas.setInstance()`, `encoder.buildAccelerationStructures()`, the `accelerationStructure` layout entry and the `BLAS_INPUT` buffer usage. A BLAS holds triangle or AABB geometry. WGSL traces rays with `enable wgpu_ray_query;` and `ray_query`. `wgpu-extended-acceleration-structure-vertex-formats` lets a BLAS take `float32x2`, `float16x2`, `float16x4`, `snorm16x2` and `snorm16x4` vertices, and `wgpu-acceleration-structure-binding-array` arrays of TLASes. `blas.destroy()` and `tlas.destroy()` let go of them, as `device.destroy()` does: the memory is freed once no recorded command or bind group holds them, and any later use is a validation error. A `maxInstances` above `maxTlasInstanceCount` is a validation error and gives an invalid TLAS. Ray tracing pipelines are not offered. |
| `Mesh shaders` | Supported | 0.12.0 | `wgpu-mesh-shader` adds `device.createMeshPipeline()` and `createMeshPipelineAsync()`, which take `mesh` and an optional `task` stage in place of `vertex` and return a `GPURenderPipeline`, and the render pass methods `drawMeshTasks()`, `drawMeshTasksIndirect()`, `multiDrawMeshTasksIndirect()` and `multiDrawMeshTasksIndirectCount()`. WGSL needs `enable wgpu_mesh_shader;`. `wgpu-mesh-shader-multiview` lets a mesh pipeline take a `multiviewMask`, up to `maxMeshMultiviewViewCount` views; without it the mask is a `TypeError`. The `maxTask…` and `maxMesh…` limits describe the GPU. |

## Examples

### Request hardware features used by a shader

```ts
const adapter = await navigator.gpu.requestAdapter();
if (!adapter) throw new Error("No WebGPU adapter");
const useF16 = adapter.features.has("shader-f16");
const device = await adapter.requestDevice({ requiredFeatures: useF16 ? ["shader-f16"] : [] });
const code = useF16
  ? "enable f16; @compute @workgroup_size(1) fn main() { let x = 1h; }"
  : "@compute @workgroup_size(1) fn main() { let x = 1f; }";
const module = device.createShaderModule({ code });
```

### Copy a video frame into a sampled texture

On DirectX 12 or Metal, bind `device.importExternalTexture({ source: video })` directly to a layout entry with `externalTexture: {}`. Submit the draw in the same task. In WGSL, declare `var picture: texture_external` and sample it with `textureSampleBaseClampToEdge(picture, sampler, uv)`.

```ts
const video = document.querySelector("video")!;
await video.play();
function copyFrame() {
  if (video.readyState < 2) { requestAnimationFrame(copyFrame); return; }
  const frame = new VideoFrame(video);
  const size = [frame.displayWidth, frame.displayHeight] as const;
  const texture = device.createTexture({ size, format: "rgba8unorm",
    usage: GPUTextureUsage.COPY_DST | GPUTextureUsage.RENDER_ATTACHMENT | GPUTextureUsage.TEXTURE_BINDING });
  device.queue.copyExternalImageToTexture({ source: frame }, { texture }, size);
  frame.close();
  // Bind texture.createView() as a texture_2d<f32> in the next pass.
}
requestAnimationFrame(copyFrame);
```

### Render a shader into a canvas every frame

`wgsl` holds a vertex entry point `vs` that emits a full-screen triangle and a fragment entry point `fs`.

```ts
const adapter = await navigator.gpu.requestAdapter();
if (!adapter) throw new Error("No WebGPU adapter on this machine");
const device = await adapter.requestDevice();
const context = canvas.getContext("webgpu")!;
const format = navigator.gpu.getPreferredCanvasFormat();
context.configure({ device, format, alphaMode: "opaque" });
const module = device.createShaderModule({ code: wgsl });
const pipeline = device.createRenderPipeline({
  layout: "auto",
  vertex: { module, entryPoint: "vs" },
  fragment: { module, entryPoint: "fs", targets: [{ format }] },
});

function frame() {
  const encoder = device.createCommandEncoder();
  const view = context.getCurrentTexture().createView();
  const pass = encoder.beginRenderPass({ colorAttachments: [{ view, loadOp: "clear", storeOp: "store" }] });
  pass.setPipeline(pipeline);
  pass.draw(3);
  pass.end();
  device.queue.submit([encoder.finish()]);
  requestAnimationFrame(frame);
}
requestAnimationFrame(frame);
```

### Halve a buffer of samples on the GPU

`device` comes from `adapter.requestDevice()`, and `samples` is a `Float32Array`.

```ts
const usage = GPUBufferUsage.STORAGE | GPUBufferUsage.COPY_SRC | GPUBufferUsage.COPY_DST;
const data = device.createBuffer({ size: samples.byteLength, usage });
const readback = device.createBuffer({ size: samples.byteLength, usage: GPUBufferUsage.COPY_DST | GPUBufferUsage.MAP_READ });
device.queue.writeBuffer(data, 0, samples);
const module = device.createShaderModule({
  code:
    "@group(0) @binding(0) var<storage, read_write> v: array<f32>;" +
    "@compute @workgroup_size(64) fn main(@builtin(global_invocation_id) id: vec3u) {" +
    " if (id.x < arrayLength(&v)) { v[id.x] = v[id.x] * 0.5; } }",
});
const pipeline = device.createComputePipeline({ layout: "auto", compute: { module, entryPoint: "main" } });
const entries = [{ binding: 0, resource: { buffer: data } }];
const group = device.createBindGroup({ layout: pipeline.getBindGroupLayout(0), entries });
const encoder = device.createCommandEncoder();
const pass = encoder.beginComputePass();
pass.setPipeline(pipeline);
pass.setBindGroup(0, group);
pass.dispatchWorkgroups(Math.ceil(samples.length / 64));
pass.end();
encoder.copyBufferToBuffer(data, 0, readback, 0, samples.byteLength);
device.queue.submit([encoder.finish()]);
await readback.mapAsync(GPUMapMode.READ);
const halved = new Float32Array(readback.getMappedRange().slice(0));
readback.unmap();
```

### Compute in a worker and send the result to the page

The worker's device is its own, on the page's adapter. The page gets the numbers in a transferred `ArrayBuffer`, without a copy. A worker has no canvas, so it renders to textures and reads them back.

```ts
// src/halve.worker.ts
declare const self: DedicatedWorkerGlobalScope<Float32Array, ArrayBuffer>;

const ready = navigator.gpu.requestAdapter().then((adapter) => {
  if (!adapter) throw new Error("No WebGPU adapter");
  return adapter.requestDevice();
});

self.onmessage = async (event) => {
  const device = await ready;
  const halved = await halve(device, event.data); // the example above, returning its Float32Array
  self.postMessage(halved.buffer, [halved.buffer]);
};
```

### Pick one of several textures per draw with a binding array

`textures` holds four textures of the same kind. Indexing with `which`, which differs between draws and fragments, is what the non-uniform indexing feature allows.

```ts
const device = await adapter.requestDevice({
  requiredFeatures: ["wgpu-texture-binding-array", "wgpu-sampled-texture-and-storage-buffer-array-non-uniform-indexing"],
});
const layout = device.createBindGroupLayout({ entries: [
  { binding: 0, visibility: GPUShaderStage.FRAGMENT, texture: {}, count: 4 },
  { binding: 1, visibility: GPUShaderStage.FRAGMENT, sampler: {} },
] });
const group = device.createBindGroup({ layout, entries: [
  { binding: 0, resource: textures.map((t) => t.createView()) },
  { binding: 1, resource: device.createSampler() },
] });
const module = device.createShaderModule({ code: `enable wgpu_binding_array;
  @group(0) @binding(0) var pictures: binding_array<texture_2d<f32>, 4>;
  @group(0) @binding(1) var filtering: sampler;
  @fragment fn fs(@location(0) uv: vec2f, @location(1) @interpolate(flat) which: u32) -> @location(0) vec4f {
    return textureSample(pictures[which], filtering, uv);
  }` });
```

### Pass a few values per draw as immediates

Immediates need no bind group and no buffer. `adapter.features` lists `immediates` where the GPU has them, and `limits.maxImmediateSize` says how many bytes.

```ts
const device = await adapter.requestDevice();
const layout = device.createPipelineLayout({ bindGroupLayouts: [], immediateSize: 16 });
const module = device.createShaderModule({ code: `struct Tint { colour: vec4f }
  var<immediate> tint: Tint;
  @fragment fn fs() -> @location(0) vec4f { return tint.colour; }` });
// After creating `pipeline` with `layout`:
pass.setPipeline(pipeline);
pass.setImmediates(0, new Float32Array([1, 0.5, 0, 1]));
pass.draw(3);
```

### Cast a ray against a triangle with a ray query

Bind `tlas` as the resource of the `acceleration_structure` binding. The shader writes 7, the instance's `customData`, when the ray hits the triangle. Geometry that is not `OPAQUE` reports candidate hits, which the shader confirms with `rayQueryConfirmIntersection()` in a `while (rayQueryProceed(&rq))` loop.

```ts
const device = await adapter.requestDevice({ requiredFeatures: ["wgpu-ray-query"] });
const vertices = new Float32Array([0, 0, 0, 1, 0, 0, 0, 1, 0]);
const vertexBuffer = device.createBuffer({ size: vertices.byteLength, usage: GPUBufferUsage.BLAS_INPUT | GPUBufferUsage.COPY_DST });
device.queue.writeBuffer(vertexBuffer, 0, vertices);
const blas = device.createBlas({
  triangles: [{ vertexFormat: "float32x3", vertexCount: 3, flags: GPUAccelerationStructureGeometryFlags.OPAQUE }],
});
const tlas = device.createTlas({ maxInstances: 1 });
tlas.setInstance(0, { blas, customData: 7 });
const encoder = device.createCommandEncoder();
encoder.buildAccelerationStructures([{ blas, triangles: [{ vertexBuffer }] }], [tlas]);
device.queue.submit([encoder.finish()]);

const code = `enable wgpu_ray_query;
  @group(0) @binding(0) var scene: acceleration_structure;
  @group(0) @binding(1) var<storage, read_write> hit: u32;
  @compute @workgroup_size(1) fn main() {
    var rq: ray_query;
    rayQueryInitialize(&rq, scene, RayDesc(RAY_FLAG_NONE, 0xFFu, 0.0, 100.0, vec3f(0.25, 0.25, -1.0), vec3f(0.0, 0.0, 1.0)));
    rayQueryProceed(&rq);
    hit = rayQueryGetCommittedIntersection(&rq).instance_custom_data;
  }`;
```

### Draw a quad from a mesh shader

A `task` stage in the descriptor runs first and decides how many mesh workgroups to start, passing them a `var<task_payload>`.

```ts
const device = await adapter.requestDevice({ requiredFeatures: ["wgpu-mesh-shader"] });
const module = device.createShaderModule({ code: `enable wgpu_mesh_shader;
  struct V { @builtin(position) p: vec4f }
  struct P { @builtin(triangle_indices) i: vec3u }
  struct Out { @builtin(vertices) v: array<V, 4>, @builtin(primitives) p: array<P, 2>,
               @builtin(vertex_count) vc: u32, @builtin(primitive_count) pc: u32 }
  var<workgroup> out: Out;
  @mesh(out) @workgroup_size(1) fn ms() {
    out.vc = 4; out.pc = 2;
    out.v[0].p = vec4f(-1, -1, 0, 1); out.v[1].p = vec4f(1, -1, 0, 1);
    out.v[2].p = vec4f(-1, 1, 0, 1); out.v[3].p = vec4f(1, 1, 0, 1);
    out.p[0].i = vec3u(0, 1, 2); out.p[1].i = vec3u(1, 3, 2);
  }
  @fragment fn fs() -> @location(0) vec4f { return vec4f(1, 0.5, 0, 1); }` });
const pipeline = device.createMeshPipeline({
  layout: "auto",
  mesh: { module, entryPoint: "ms" },
  fragment: { module, entryPoint: "fs", targets: [{ format: "rgba8unorm" }] },
});
// In a render pass:
pass.setPipeline(pipeline);
pass.drawMeshTasks(1);
```

## Edge cases

- `getPreferredCanvasFormat()` returns `"bgra8unorm"`. `configure` takes `rgba8unorm` and `bgra8unorm` only, and throws `NotSupportedError` for another format, a `colorSpace` other than `"srgb"`, or extended tone mapping.
- `getCurrentTexture()` before `configure` throws `InvalidStateError`, and on a canvas with zero width or height it throws `OperationError`.
- WGSL is always validated. Errors reach `pushErrorScope` and `popErrorScope` as `GPUValidationError`, or the device's `uncapturederror` event.
- `getContext("webgpu")` on a canvas that already has a 2D context returns `null`.
- In a worker, `copyExternalImageToTexture()` with a source other than an `ImageBitmap` or an `ImageData` throws a `TypeError`.

## Limitations

- On Vulkan, use `copyExternalImageToTexture` with a regular sampled texture. The Vulkan backend in wgpu 31 rejects external texture imports with `NotSupportedError`.
- Video imports and external copies support sRGB. The system player supplies no CORS metadata for remote HTTP media, so reading those video frames raises `SecurityError`. Local assets, data URLs and local media streams can supply frames.
- A worker has no `GPUCanvasContext`, `importExternalTexture()`, `GPUExternalTexture` or `VideoFrame`, and its `copyExternalImageToTexture()` takes an `ImageBitmap` or an `ImageData` only.
- On DirectX 12, a draw from `multiDrawIndirectCount()` gives `@builtin(vertex_index)` and `@builtin(instance_index)` without the draw's first vertex and first instance. Read the vertices from a vertex buffer, which does honour them.
- On DirectX 12, a mesh pipeline fails to compile when its task payload struct has a vector member: keep the payload to scalars. `@builtin(view_index)` reads 0 in the fragment stage of a mesh pipeline; read it in the mesh stage and pass it on as a `@per_primitive` value.
- On DirectX 12, a shader whose invocations may write the same texel of a storage texture taken from a binding array can fail to compile with error X3694: give each invocation its own texel.
- The acceleration structure API has no BLAS compaction, and wgpu's pipeline statistics queries (which wgpu 31 does not report on DirectX 12), ray tracing pipelines, ray hit vertex return and mesh shader points are not offered.

## Types

### AddEventListenerOptions

```ts
interface AddEventListenerOptions extends EventListenerOptions {
    once?: boolean;
    passive?: boolean;
    signal?: AbortSignal;
}
```

### EventListenerOptions

```ts
interface EventListenerOptions {
    capture?: boolean;
}
```

### EventListenerOrEventListenerObject

```ts
type EventListenerOrEventListenerObject = EventListener | EventListenerObject;
```

### GPUBlasDescriptor

Triangle or AABB geometry, one kind per BLAS.

```ts
type GPUBlasDescriptor = GPUAccelerationStructureDescriptorBase & ({
    triangles: Iterable<GPUBlasTriangleGeometrySizeDescriptor>;
    aabbs?: undefined;
} | {
    aabbs: Iterable<GPUBlasAabbGeometrySizeDescriptor>;
    triangles?: undefined;
});
```

### GPUCommandEncoder

```ts
interface GPUCommandEncoder extends GPUObjectBase, GPUCommandsMixin, GPUDebugCommandsMixin {
    /**
     * Begins encoding a render pass described by `descriptor`.
     * @param descriptor - Description of the {@link GPURenderPassEncoder} to create.
     */
    beginRenderPass(descriptor: GPURenderPassDescriptor): GPURenderPassEncoder;
    beginComputePass(descriptor?: GPUComputePassDescriptor): GPUComputePassEncoder;
    /**
     * Shorthand, equivalent to {@link GPUCommandEncoder#copyBufferToBuffer}.
     */
    copyBufferToBuffer(source: GPUBuffer, destination: GPUBuffer, size?: GPUSize64): undefined;
    /**
     * Encode a command into the {@link GPUCommandEncoder} that copies data from a sub-region of a
     * {@link GPUBuffer} to a sub-region of another {@link GPUBuffer}.
     * @param source - The {@link GPUBuffer} to copy from.
     * @param sourceOffset - Offset in bytes into `source` to begin copying from.
     * @param destination - The {@link GPUBuffer} to copy to.
     * @param destinationOffset - Offset in bytes into `destination` to place the copied data.
     * @param size - Bytes to copy. Defaults to the size of the buffer `source` minus `sourceOffset`.
     */
    copyBufferToBuffer(source: GPUBuffer, sourceOffset: GPUSize64, destination: GPUBuffer, destinationOffset: GPUSize64, size?: GPUSize64): undefined;
    /**
     * Encode a command into the {@link GPUCommandEncoder} that copies data from a sub-region of a
     * {@link GPUBuffer} to a sub-region of one or multiple continuous texture subresources.
     * @param source - Combined with `copySize`, defines the region of the source buffer.
     * @param destination - Combined with `copySize`, defines the region of the destination texture subresource.
     * 	`copySize`:
     */
    copyBufferToTexture(source: GPUTexelCopyBufferInfo, destination: GPUTexelCopyTextureInfo, copySize: GPUExtent3DStrict): undefined;
    /**
     * Encode a command into the {@link GPUCommandEncoder} that copies data from a sub-region of one or
     * multiple continuous texture subresources to a sub-region of a {@link GPUBuffer}.
     * @param source - Combined with `copySize`, defines the region of the source texture subresources.
     * @param destination - Combined with `copySize`, defines the region of the destination buffer.
     * 	`copySize`:
     */
    copyTextureToBuffer(source: GPUTexelCopyTextureInfo, destination: GPUTexelCopyBufferInfo, copySize: GPUExtent3DStrict): undefined;
    /**
     * Encode a command into the {@link GPUCommandEncoder} that copies data from a sub-region of one
     * or multiple contiguous texture subresources to another sub-region of one or
     * multiple continuous texture subresources.
     * @param source - Combined with `copySize`, defines the region of the source texture subresources.
     * @param destination - Combined with `copySize`, defines the region of the destination texture subresources.
     * 	`copySize`:
     */
    copyTextureToTexture(source: GPUTexelCopyTextureInfo, destination: GPUTexelCopyTextureInfo, copySize: GPUExtent3DStrict): undefined;
    /**
     * Encode a command into the {@link GPUCommandEncoder} that fills a sub-region of a
     * {@link GPUBuffer} with zeros.
     * @param buffer - The {@link GPUBuffer} to clear.
     * @param offset - Offset in bytes into `buffer` where the sub-region to clear begins.
     * @param size - Size in bytes of the sub-region to clear. Defaults to the size of the buffer minus `offset`.
     */
    clearBuffer(buffer: GPUBuffer, offset?: GPUSize64, size?: GPUSize64): undefined;
    /**
     * Resolves query results from a {@link GPUQuerySet} out into a range of a {@link GPUBuffer}.
     * 	querySet:
     * 	firstQuery:
     * 	queryCount:
     * 	destination:
     * 	destinationOffset:
     */
    resolveQuerySet(querySet: GPUQuerySet, firstQuery: GPUSize32, queryCount: GPUSize32, destination: GPUBuffer, destinationOffset: GPUSize64): undefined;
    /**
     * Completes recording of the commands sequence and returns a corresponding {@link GPUCommandBuffer}.
     * 	descriptor:
     */
    finish(descriptor?: GPUCommandBufferDescriptor): GPUCommandBuffer;
}
new GPUCommandEncoder(): never
interface GPUCommandEncoder {
    copyBufferToTexture(source: GPUTexelCopyBufferInfo, destination: GPUNativeTexelCopyTextureInfo, copySize: GPUExtent3D): undefined;
    copyTextureToBuffer(source: GPUNativeTexelCopyTextureInfo, destination: GPUTexelCopyBufferInfo, copySize: GPUExtent3D): undefined;
    copyTextureToTexture(source: GPUNativeTexelCopyTextureInfo, destination: GPUNativeTexelCopyTextureInfo, copySize: GPUExtent3D): undefined;
    /** Needs `wgpu-clear-texture`. */
    clearTexture(texture: GPUTexture, range?: GPUNativeImageSubresourceRange): undefined;
    /** Needs `wgpu-timestamp-query-inside-encoders`. */
    writeTimestamp(querySet: GPUQuerySet, queryIndex: GPUSize32): undefined;
    /** Builds the BLASes, then the TLASes. Needs `wgpu-ray-query`. */
    buildAccelerationStructures(blas: Iterable<GPUBlasBuildEntry>, tlas: Iterable<GPUTlas>): undefined;
}
```

### GPUMeshPipelineDescriptor

A mesh pipeline: `task` and `mesh` stages in place of `vertex`. Needs `wgpu-mesh-shader`.

```ts
interface GPUMeshPipelineDescriptor extends GPUPipelineDescriptorBase {
    task?: GPUProgrammableStage;
    mesh: GPUProgrammableStage;
    primitive?: GPUPrimitiveState;
    depthStencil?: GPUNativeDepthStencilState;
    multisample?: GPUMultisampleState;
    fragment?: GPUNativeFragmentState;
    /** Needs `wgpu-mesh-shader-multiview`. */
    multiviewMask?: GPUSize32;
}
```

### GPUNativeBindGroupDescriptor

```ts
interface GPUNativeBindGroupDescriptor extends Omit<GPUBindGroupDescriptor, "entries"> {
    entries: Iterable<GPUNativeBindGroupEntry>;
}
```

### GPUNativeBindGroupLayoutDescriptor

```ts
interface GPUNativeBindGroupLayoutDescriptor extends Omit<GPUBindGroupLayoutDescriptor, "entries"> {
    entries: Iterable<GPUNativeBindGroupLayoutEntry>;
}
```

### GPUNativeRenderBundleEncoderDescriptor

```ts
interface GPUNativeRenderBundleEncoderDescriptor extends Omit<GPURenderBundleEncoderDescriptor, "colorFormats" | "depthStencilFormat"> {
    colorFormats: Iterable<GPUNativeTextureFormat | null | undefined>;
    depthStencilFormat?: GPUNativeTextureFormat;
}
```

### GPUNativeRenderPipelineDescriptor

```ts
interface GPUNativeRenderPipelineDescriptor extends Omit<GPURenderPipelineDescriptor, "fragment" | "depthStencil"> {
    fragment?: GPUNativeFragmentState;
    depthStencil?: GPUNativeDepthStencilState;
}
```

### GPUNativeSamplerDescriptor

```ts
interface GPUNativeSamplerDescriptor extends Omit<GPUSamplerDescriptor, "addressModeU" | "addressModeV" | "addressModeW"> {
    addressModeU?: GPUNativeAddressMode;
    addressModeV?: GPUNativeAddressMode;
    addressModeW?: GPUNativeAddressMode;
    borderColor?: GPUSamplerBorderColor;
}
```

### GPUNativeTextureDescriptor

```ts
interface GPUNativeTextureDescriptor extends Omit<GPUTextureDescriptor, "format" | "viewFormats"> {
    format: GPUNativeTextureFormat;
    viewFormats?: Iterable<GPUNativeTextureFormat>;
}
```

### GPUQueue

```ts
interface GPUQueue extends GPUObjectBase {
    /**
     * Schedules the execution of the command buffers by the GPU on this queue.
     * Submitted command buffers cannot be used again.
     * 	`commandBuffers`:
     */
    submit(commandBuffers: Iterable<GPUCommandBuffer>): undefined;
    /**
     * Returns a Promise that resolves once this queue finishes processing all the work submitted
     * up to this moment.
     * Resolution of this Promise implies the completion of
     * {@link GPUBuffer#mapAsync} calls made prior to that call,
     * on {@link GPUBuffer}s last used exclusively on that queue.
     */
    onSubmittedWorkDone(): Promise<undefined>;
    /**
     * Issues a write operation of the provided data into a {@link GPUBuffer}.
     * @param buffer - The buffer to write to.
     * @param bufferOffset - Offset in bytes into `buffer` to begin writing at.
     * @param data - Data to write into `buffer`.
     * @param dataOffset - Offset in into `data` to begin writing from. Given in elements if
     * 	`data` is a `TypedArray` and bytes otherwise.
     * @param size - Size of content to write from `data` to `buffer`. Given in elements if
     * 	`data` is a `TypedArray` and bytes otherwise.
     */
    writeBuffer(buffer: GPUBuffer, bufferOffset: GPUSize64, data: GPUAllowSharedBufferSource, dataOffset?: GPUSize64, size?: GPUSize64): undefined;
    /**
     * Issues a write operation of the provided data into a {@link GPUTexture}.
     * @param destination - The texture subresource and origin to write to.
     * @param data - Data to write into `destination`.
     * @param dataLayout - Layout of the content in `data`.
     * @param size - Extents of the content to write from `data` to `destination`.
     */
    writeTexture(destination: GPUTexelCopyTextureInfo, data: GPUAllowSharedBufferSource, dataLayout: GPUTexelCopyBufferLayout, size: GPUExtent3DStrict): undefined;
    /**
     * Issues a copy operation of the contents of a platform image/canvas
     * into the destination texture.
     * This operation performs {@link https://www.w3.org/TR/webgpu/#color-space-conversions | color encoding} into the destination
     * encoding according to the parameters of {@link GPUCopyExternalImageDestInfo}.
     * Copying into a `-srgb` texture results in the same texture bytes, not the same decoded
     * values, as copying into the corresponding non-`-srgb` format.
     * Thus, after a copy operation, sampling the destination texture has
     * different results depending on whether its format is `-srgb`, all else unchanged.
     * <!-- POSTV1(srgb-linear): If added, explain here how it interacts. -->
     * @param source - source image and origin to copy to `destination`.
     * @param destination - The texture subresource and origin to write to, and its encoding metadata.
     * @param copySize - Extents of the content to write from `source` to `destination`.
     */
    copyExternalImageToTexture(source: GPUCopyExternalImageSourceInfo, destination: GPUCopyExternalImageDestInfo, copySize: GPUExtent3DStrict): undefined;
}
new GPUQueue(): never
interface GPUQueue {
    writeTexture(destination: GPUNativeTexelCopyTextureInfo, data: GPUAllowSharedBufferSource, dataLayout: GPUTexelCopyBufferLayout, size: GPUExtent3D): undefined;
}
```

### GPURenderBundleEncoderDescriptor

```ts
interface GPURenderBundleEncoderDescriptor extends GPURenderPassLayout {
    /**
     * If `true`, indicates that the render bundle does not modify the depth component of the
     * {@link GPURenderPassDepthStencilAttachment} of any render pass the render bundle is executed
     * in.
     * See read-only depth-stencil.
     */
    depthReadOnly?: boolean;
    /**
     * If `true`, indicates that the render bundle does not modify the stencil component of the
     * {@link GPURenderPassDepthStencilAttachment} of any render pass the render bundle is executed
     * in.
     * See read-only depth-stencil.
     */
    stencilReadOnly?: boolean;
}
interface GPURenderBundleEncoderDescriptor {
    multiviewMask?: GPUSize32;
}
```

### GPURenderPipelineDescriptor

`multiviewMask` needs `wgpu-multiview`: one bit per array layer drawn.

```ts
interface GPURenderPipelineDescriptor extends GPUPipelineDescriptorBase {
    /**
     * Describes the vertex shader entry point of the pipeline and its input buffer layouts.
     */
    vertex: GPUVertexState;
    /**
     * Describes the primitive-related properties of the pipeline.
     */
    primitive?: GPUPrimitiveState;
    /**
     * Describes the optional depth-stencil properties, including the testing, operations, and bias.
     */
    depthStencil?: GPUDepthStencilState;
    /**
     * Describes the multi-sampling properties of the pipeline.
     */
    multisample?: GPUMultisampleState;
    /**
     * Describes the fragment shader entry point of the pipeline and its output colors. If
     * not map/exist|provided, the {@link https://www.w3.org/TR/webgpu/#no-color-output} mode is enabled.
     */
    fragment?: GPUFragmentState;
}
interface GPURenderPipelineDescriptor {
    multiviewMask?: GPUSize32;
}
```

### GPUSupportedLimits

```ts
interface GPUSupportedLimits {
    readonly maxTextureDimension1D: number;
    readonly maxTextureDimension2D: number;
    readonly maxTextureDimension3D: number;
    readonly maxTextureArrayLayers: number;
    readonly maxBindGroups: number;
    readonly maxBindGroupsPlusVertexBuffers: number;
    readonly maxBindingsPerBindGroup: number;
    readonly maxDynamicUniformBuffersPerPipelineLayout: number;
    readonly maxDynamicStorageBuffersPerPipelineLayout: number;
    readonly maxSampledTexturesPerShaderStage: number;
    readonly maxSamplersPerShaderStage: number;
    readonly maxStorageBuffersPerShaderStage: number;
    /**
     * @todo Temporarily optional until all browsers have implemented it.
     * Check support before using. (Use the non-null assertion operator `!` where needed.)
     */
    readonly maxStorageBuffersInVertexStage?: number;
    /**
     * @todo Temporarily optional until all browsers have implemented it.
     * Check support before using. (Use the non-null assertion operator `!` where needed.)
     */
    readonly maxStorageBuffersInFragmentStage?: number;
    readonly maxStorageTexturesPerShaderStage: number;
    /**
     * @todo Temporarily optional until all browsers have implemented it.
     * Check support before using. (Use the non-null assertion operator `!` where needed.)
     */
    readonly maxStorageTexturesInVertexStage?: number;
    /**
     * @todo Temporarily optional until all browsers have implemented it.
     * Check support before using. (Use the non-null assertion operator `!` where needed.)
     */
    readonly maxStorageTexturesInFragmentStage?: number;
    readonly maxUniformBuffersPerShaderStage: number;
    readonly maxUniformBufferBindingSize: number;
    readonly maxStorageBufferBindingSize: number;
    readonly minUniformBufferOffsetAlignment: number;
    readonly minStorageBufferOffsetAlignment: number;
    readonly maxVertexBuffers: number;
    readonly maxBufferSize: number;
    readonly maxVertexAttributes: number;
    readonly maxVertexBufferArrayStride: number;
    readonly maxInterStageShaderVariables: number;
    readonly maxColorAttachments: number;
    readonly maxColorAttachmentBytesPerSample: number;
    readonly maxComputeWorkgroupStorageSize: number;
    readonly maxComputeInvocationsPerWorkgroup: number;
    readonly maxComputeWorkgroupSizeX: number;
    readonly maxComputeWorkgroupSizeY: number;
    readonly maxComputeWorkgroupSizeZ: number;
    readonly maxComputeWorkgroupsPerDimension: number;
    readonly maxImmediateSize: number;
}
new GPUSupportedLimits(): never
interface GPUSupportedLimits {
    readonly maxMultiviewViewCount: number;
    readonly maxBindingArrayElementsPerShaderStage: number;
    readonly maxBindingArraySamplerElementsPerShaderStage: number;
    readonly maxBindingArrayAccelerationStructureElementsPerShaderStage: number;
    readonly maxBlasPrimitiveCount: number;
    readonly maxBlasGeometryCount: number;
    readonly maxTlasInstanceCount: number;
    readonly maxAccelerationStructuresPerShaderStage: number;
    readonly maxBuffersAndAccelerationStructuresPerShaderStage: number;
    readonly maxTaskWorkgroupTotalCount: number;
    readonly maxTaskWorkgroupsPerDimension: number;
    readonly maxMeshWorkgroupTotalCount: number;
    readonly maxMeshWorkgroupsPerDimension: number;
    readonly maxTaskInvocationsPerWorkgroup: number;
    readonly maxTaskInvocationsPerDimension: number;
    readonly maxMeshInvocationsPerWorkgroup: number;
    readonly maxMeshInvocationsPerDimension: number;
    readonly maxTaskPayloadSize: number;
    readonly maxMeshOutputVertices: number;
    readonly maxMeshOutputPrimitives: number;
    readonly maxMeshOutputLayers: number;
    readonly maxMeshMultiviewViewCount: number;
}
```

### GPUTexture

```ts
interface GPUTexture extends GPUObjectBase {
    /**
     * Creates a {@link GPUTextureView}.
     * @param descriptor - Description of the {@link GPUTextureView} to create.
     */
    createView(descriptor?: GPUTextureViewDescriptor): GPUTextureView;
    /**
     * Destroys the {@link GPUTexture}.
     */
    destroy(): undefined;
    /**
     * The width of this {@link GPUTexture}.
     */
    readonly width: GPUIntegerCoordinateOut;
    /**
     * The height of this {@link GPUTexture}.
     */
    readonly height: GPUIntegerCoordinateOut;
    /**
     * The depth or layer count of this {@link GPUTexture}.
     */
    readonly depthOrArrayLayers: GPUIntegerCoordinateOut;
    /**
     * The number of mip levels of this {@link GPUTexture}.
     */
    readonly mipLevelCount: GPUIntegerCoordinateOut;
    /**
     * The number of sample count of this {@link GPUTexture}.
     */
    readonly sampleCount: GPUSize32Out;
    /**
     * The dimension of the set of texel for each of this {@link GPUTexture}'s subresources.
     */
    readonly dimension: GPUTextureDimension;
    /**
     * The format of this {@link GPUTexture}.
     */
    readonly format: GPUTextureFormat;
    /**
     * The allowed usages for this {@link GPUTexture}.
     */
    readonly usage: GPUFlagsConstant;
    /**
     * On devices without "core-features-and-limits", views created from this
     * texture must have this as their dimension.
     *
     * On devices with "core-features-and-limits", this is undefined, and there is
     * no such restriction.
     *
     * @todo Temporarily optional until all browsers have implemented it.
     * It is safe to access on any browser, as it will just (correctly) return
     * `undefined` if not implemented. Note, depending on the device, `undefined`
     * is a valid value even in browsers that implement this attribute. (So be
     * careful if using the non-null assertion operator `!` on this.)
     */
    readonly textureBindingViewDimension?: GPUTextureViewDimension | undefined;
}
new GPUTexture(): never
interface GPUTexture {
    createView(descriptor?: GPUNativeTextureViewDescriptor): GPUTextureView;
}
```

### GPUTlasDescriptor

```ts
interface GPUTlasDescriptor extends GPUAccelerationStructureDescriptorBase {
    maxInstances: GPUSize32;
}
```

### GPUTlasInstance

```ts
interface GPUTlasInstance {
    blas: GPUBlas;
    /** A row-major 3x4 matrix; identity by default. */
    transform?: Iterable<number>;
    /** 24 bits, read in WGSL as `instance_custom_data`. */
    customData?: GPUSize32;
    mask?: number;
    /** `GPUAccelerationStructureInstanceFlags` bits. */
    flags?: GPUFlagsConstant;
}
```

## Related

- [OffscreenCanvas](offscreen-canvas.md)
- [WebGL](webgl.md)
- [WebGL 2](webgl-2.md)
- [Web Workers](web-workers.md)
