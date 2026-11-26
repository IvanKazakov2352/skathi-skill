# WebGL

> Renders 3D graphics on a canvas with an OpenGL ES 2.0 API.

Source: https://skathi.land/web-platform/webgl/

- Kind: API (Graphics and media)
- Status in Skathi: Deprecated
- Platforms: Windows: deprecated, macOS: deprecated, Linux: deprecated
- MDN: https://developer.mozilla.org/docs/Web/API/WebGLRenderingContext

## Behavior

- `getContext('webgl')` returns `null`.

## Examples

### Instead: set up a WebGPU canvas

```ts
const context = canvas.getContext("webgpu");
const adapter = await navigator.gpu.requestAdapter();
if (!context || !adapter) throw new Error("WebGPU is unavailable on this machine");
const device = await adapter.requestDevice();
context.configure({ device, format: navigator.gpu.getPreferredCanvasFormat() });
```

## Edge cases

- The first `getContext("webgl")` logs an advisory; later calls return `null` silently.

## Instead

Use WebGPU.

## Related

- [WebGPU](webgpu.md)
- [WebGL 2](webgl-2.md)
