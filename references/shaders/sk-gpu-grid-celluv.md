# cellUv

> The centre of `cell` in 0..1 across a grid of `size`: where to sample a texture of the grid's size.

Source: https://skathi.land/shaders/sk-gpu-grid-celluv/

- Kind: Function (sk.gpu.grid)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.grid;

/// The centre of `cell` in 0..1 across a grid of `size`: where to sample a texture of the grid's size.
float2 cellUv(uint2 cell, uint2 size);
/// The centre of `cell` in 0..1 across a grid of `size`.
float3 cellUv(uint3 cell, uint3 size);
```
