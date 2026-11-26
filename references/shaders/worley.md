# worley

> Cellular (Worley) noise: distances to the nearest and second-nearest feature points, and the nearest one's cell and id, in 2D, tiling 2D and 3D.

Source: https://skathi.land/shaders/worley/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Cell { float f1; float f2; float2 cell; uint id; float2 toNearest; };
struct Cell3 { float f1; float f2; float3 cell; uint id; };

Cell worley(float2 p, float jitter = 1.0);
Cell worley(float2 p, float jitter, float2 period);
Cell3 worley(float3 p, float jitter = 1.0);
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
