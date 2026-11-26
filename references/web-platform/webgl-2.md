# WebGL 2

> Renders 3D graphics on a canvas with an OpenGL ES 3.0 API.

Source: https://skathi.land/web-platform/webgl-2/

- Kind: API (Graphics and media)
- Status in Skathi: Deprecated
- Platforms: Windows: deprecated, macOS: deprecated, Linux: deprecated
- MDN: https://developer.mozilla.org/docs/Web/API/WebGL2RenderingContext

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

- `getContext("webgl2")` returns `null`; the first call logs an advisory.

## Instead

Use WebGPU.

## Related

- [WebGPU](webgpu.md)
- [WebGL](webgl.md)
