# clampCell

> `cell` held inside a row of `size` cells: a neighbour past an end is the cell at it.

Source: https://skathi.land/shaders/sk-gpu-grid-clampcell/

- Kind: Function (sk.gpu.grid)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.grid;

/// `cell` held inside a row of `size` cells: a neighbour past an end is the cell at it.
uint clampCell(int cell, uint size);
/// `cell` held inside a grid of `size`: a neighbour past the edge is the cell on it.
uint2 clampCell(int2 cell, uint2 size);
/// `cell` held inside a grid of `size`.
uint3 clampCell(int3 cell, uint3 size);
```
