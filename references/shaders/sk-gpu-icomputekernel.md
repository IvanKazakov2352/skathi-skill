# IComputeKernel

> A compute kernel, with `[SkWorkgroup(x, y, z)]` on the struct. The build writes its entry point; `loadShader` gives it as `shader.compute`, and `shader.dispatchSize(width, height, depth)` the workgroups that cover a grid of that size.

Source: https://skathi.land/shaders/sk-gpu-icomputekernel/

- Kind: Interface (sk.gpu)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu;

interface IComputeKernel
{
    /// Runs once per invocation: `id` is its global invocation id. The last workgroups reach past the grid; check `inGrid` of `sk.gpu.grid`.
    void run(uint3 id);
}
```
