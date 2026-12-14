# gridIndex

> Where `cell` is in a grid of `size`, as an index into a buffer: `y * width + x`.

Source: https://skathi.land/shaders/sk-gpu-grid-gridindex/

- Kind: Function (sk.gpu.grid)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.grid;

/// Where `cell` is in a grid of `size`, as an index into a buffer: `y * width + x`.
uint gridIndex(uint2 cell, uint2 size);
/// Where `cell` is in a grid of `size`, as an index into a buffer: `(z * height + y) * width + x`.
uint gridIndex(uint3 cell, uint3 size);
```
