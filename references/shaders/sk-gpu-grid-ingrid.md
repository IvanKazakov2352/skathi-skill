# inGrid

> Whether `cell` is in a grid of `size`. A kernel runs whole workgroups, so where the grid is not a multiple of the workgroup size the last ones reach past it.

Source: https://skathi.land/shaders/sk-gpu-grid-ingrid/

- Kind: Function (sk.gpu.grid)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.grid;

/// Whether `cell` is in a grid of `size`. A kernel runs whole workgroups, so where the grid is not a multiple of the workgroup size the last ones reach past it.
bool inGrid(uint2 cell, uint2 size);
/// Whether `cell` is in a grid of `size`.
bool inGrid(uint3 cell, uint3 size);
```
