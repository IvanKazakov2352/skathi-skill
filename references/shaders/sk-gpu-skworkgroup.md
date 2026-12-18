# [SkWorkgroup]

> The workgroup size of a compute entry point, as Slang's `[numthreads]`; `y` and `z` default to 1, and without it the workgroup is one invocation.

Source: https://skathi.land/shaders/sk-gpu-skworkgroup/

- Kind: Attribute (sk.gpu)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu;

/// The workgroup size of a compute entry point, as Slang's `[numthreads]`; `y` and `z` default to 1, and without it the workgroup is one invocation.
[SkWorkgroup(int x, int y = 1, int z = 1)]
[SkWorkgroup(int x, int y = 1, int z = 1)]
```
