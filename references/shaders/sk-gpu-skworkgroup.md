# [SkWorkgroup]

> The workgroup size of a compute entry point or an `IComputeKernel`; `y` and `z` default to 1.

Source: https://skathi.land/shaders/sk-gpu-skworkgroup/

- Kind: Attribute (sk.gpu)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu;

[SkWorkgroup(int x, int y = 1, int z = 1)]
```
