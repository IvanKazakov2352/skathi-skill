# gridCell

> The cell at `index` of a grid of `size`.

Source: https://skathi.land/shaders/sk-gpu-grid-gridcell/

- Kind: Function (sk.gpu.grid)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.grid;

/// The cell at `index` of a grid of `size`.
uint2 gridCell(uint index, uint2 size);
/// The cell at `index` of a grid of `size`.
uint3 gridCell(uint index, uint3 size);
```
