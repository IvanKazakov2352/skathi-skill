# worleyEdge

> Distance from p to the nearest edge of its Voronoi cell, in cells: 0 on an edge. Exact bisector distance, not F2 - F1. 18 `pcg3d` (two 3x3 searches).

Source: https://skathi.land/shaders/worley-edge/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

float worleyEdge(float2 p, float jitter = 1.0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in cells. |
| `jitter` (optional) | `float` | As for `worley`. Default: `1.0`. |

Returns: ≥ 0, at most about 0.62 at the middle of a cell.

## Behavior

- Measured to the bisector between the nearest point and each neighbour, so lines drawn with it keep one width; `f2 - f1` does not.
- Cost: two 3 × 3 searches, 18 `pcg3d`.

## Examples

### Cell walls 2 px wide

```slang
float cell = 40.0;
float d = worleyEdge(input.px / cell) * cell;
return float4(1.0, 1.0, 1.0, 1.0) * (1.0 - smoothstep(1.0, 2.0, d)) * input.coverage;
```

## Related

- [worley](worley.md)
