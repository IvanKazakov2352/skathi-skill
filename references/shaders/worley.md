# worley

> Cellular (Worley) noise: distances to the nearest and second-nearest feature points, and the nearest one's cell and id, in 2D, tiling 2D and 3D.

Source: https://skathi.land/shaders/worley/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

/// Cellular (Worley) noise: one feature point per cell, searched over the 3x3 cells around p (9 `pcg3d`). `jitter` 0 is a square grid, 1 (default) fully random.
Cell worley(float2 p, float jitter = 1.0);
/// `worley` that repeats every `period` cells (rounded, at least 1) on each axis.
Cell worley(float2 p, float jitter, float2 period);
/// 3D cellular noise over the 27 cells around p (27 `pcg3d`).
Cell3 worley(float3 p, float jitter = 1.0);
/// The nearest and second-nearest feature points of cellular (Worley) noise at a point.
struct Cell
{
    /// Distance to the nearest feature point, in cells: 0 at the point, about 0..1.1.
    float f1;
    /// Distance to the second-nearest, >= f1.
    float f2;
    /// The lattice cell of the nearest feature point (integer coordinates).
    float2 cell;
    /// A hash of that cell: the same across the whole Voronoi region, for a colour or a random value.
    uint id;
    /// From the point to the nearest feature point, in cells.
    float2 toNearest;
}
/// Cellular noise in 3D, for a pattern that changes with time: `worley(float3(p, t))`.
struct Cell3
{
    /// Distance to the nearest feature point, in cells.
    float f1;
    /// Distance to the second-nearest, >= f1.
    float f2;
    /// The lattice cell of the nearest feature point.
    float3 cell;
    /// A hash of that cell.
    uint id;
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2, float3` | The point, in cells: one feature point per cell. |
| `jitter` (optional) | `float` | 0 puts each point at its cell's centre (a square grid), 1 anywhere in the cell. Default: `1.0`. |
| `period` | `float2` | Cells after which the pattern repeats, rounded, at least 1. |

Returns: `f1` in cells, 0 on a point and below about 1.1; `f2` ≥ `f1`, below about 1.45. `id` is the same over the whole Voronoi region of a point.

## Behavior

- Cost: 2D searches 3 × 3 cells (9 `pcg3d`), 3D 27 cells (27 `pcg3d`).
- `f2 - f1` is 0 on the cell boundaries but is not a distance; `worleyEdge` is the exact distance to them.
- `float(cell.id) / 4294967296.0` turns the id into a value in [0, 1) for a colour per cell.

## Examples

### Stained glass

```slang
import sk;
import sk.noise;

[SkEffect("stained-glass")]
struct StainedGlass : IEffect
{
    float4 shade(EffectInput input)
    {
        float2 p = input.px / 36.0;
        Cell c = worley(p);
        float3 rgb = hash3(c.cell + 0.5) * 0.8 + 0.2;
        float lead = smoothstep(0.03, 0.06, worleyEdge(p));
        return float4(rgb * lead, 1.0) * input.coverage;
    }
};
```

## Related

- [worleyEdge](worley-edge.md)
- [hash](hash.md)
