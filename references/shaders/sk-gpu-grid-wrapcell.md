# wrapCell

> `cell` wrapped onto a ring of `size` cells: -1 is the last. For the neighbours of a cell on a row without ends, such as angles around a circle.

Source: https://skathi.land/shaders/sk-gpu-grid-wrapcell/

- Kind: Function (sk.gpu.grid)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.grid;

/// `cell` wrapped onto a ring of `size` cells: -1 is the last. For the neighbours of a cell on a row without ends, such as angles around a circle.
uint wrapCell(int cell, uint size);
/// `cell` wrapped onto a grid of `size` as onto a torus: (-1, 0) is the last cell of the first row. For the neighbours of a cell on a grid without edges.
uint2 wrapCell(int2 cell, uint2 size);
/// `cell` wrapped onto a grid of `size` as onto a torus.
uint3 wrapCell(int3 cell, uint3 size);
```
