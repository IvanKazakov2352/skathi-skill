# WebGPU

> Renders and computes on the GPU.

Source: https://skathi.land/web-platform/webgpu/

- Kind: API (Graphics and media)
- Status in Skathi: Partial since 0.2.0
- Platforms: Windows: partial, macOS: partial, Linux: partial
- New in 0.9: Hardware-backed optional features, importExternalTexture(), copyExternalImageToTexture() with video, VideoFrame arrived in 0.9.0.
- MDN: https://developer.mozilla.org/docs/Web/API/GPU

## Behavior

- The runtime includes the official `@webgpu/types` declarations. Read `adapter.features` to discover this GPU's capabilities and pass the features your shader needs in `requiredFeatures`.
- Windows (DirectX 12), macOS (Metal) and Linux (Vulkan) can report `depth-clip-control`, `depth32float-stencil8`, `texture-compression-bc`, `texture-compression-bc-sliced-3d`, `timestamp-query`, `indirect-first-instance`, `shader-f16`, `rg11b10ufloat-renderable`, `bgra8unorm-storage`, `float32-filterable`, `float32-blendable`, `dual-source-blending`, `primitive-index` and `subgroups`. Availability depends on the GPU and driver.
- Metal and Vulkan can additionally report `texture-compression-etc2`, `texture-compression-astc`, `texture-compression-astc-sliced-3d` and `clip-distances`. Either sliced-3D feature also enables its base compression feature.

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
| `onuncapturederror` | Supported | 0.5.0 | The same events as `addEventListener("uncapturederror", …)`. |
| `device.adapterInfo` | Supported | 0.5.0 | With `subgroups` enabled, the device reports the adapter's subgroup size range. The default range is 4 to 128. |
| `navigator.gpu.wgslLanguageFeatures` | Supported | 0.5.0 | The WGSL language extensions the shader compiler implements: `readonly_and_readwrite_storage_textures`, `packed_4x8_integer_dot_product` and `pointer_composite_access`. |
| `textureBindingViewDimension` | Supported | 0.5.0 | `undefined`: every device is a `core-features-and-limits` device. |
| `GPUTextureUsage.TRANSIENT_ATTACHMENT` | Supported | 0.5.0 |  |
| `maxBindGroupsPlusVertexBuffers` | Supported | 0.5.0 | With `maxImmediateSize` and the per-stage `maxStorageBuffersInVertexStage`, `maxStorageBuffersInFragmentStage`, `maxStorageTexturesInVertexStage` and `maxStorageTexturesInFragmentStage`, which equal the per-shader-stage limits. |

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

## Edge cases

- `getPreferredCanvasFormat()` returns `"bgra8unorm"`. `configure` takes `rgba8unorm` and `bgra8unorm` only, and throws `NotSupportedError` for another format, a `colorSpace` other than `"srgb"`, or extended tone mapping.
- `getCurrentTexture()` before `configure` throws `InvalidStateError`, and on a canvas with zero width or height it throws `OperationError`.
- WGSL is always validated. Errors reach `pushErrorScope` and `popErrorScope` as `GPUValidationError`, or the device's `uncapturederror` event.
- `getContext("webgpu")` on a canvas that already has a 2D context returns `null`.

## Limitations

- On Vulkan, use `copyExternalImageToTexture` with a regular sampled texture. The Vulkan backend in wgpu 30 rejects external texture imports with `NotSupportedError`.
- Video imports and external copies support sRGB. The system player supplies no CORS metadata for remote HTTP media, so reading those video frames raises `SecurityError`. Local assets, data URLs and local media streams can supply frames.

## Related

- [OffscreenCanvas](offscreen-canvas.md)
- [WebGL](webgl.md)
- [WebGL 2](webgl-2.md)
