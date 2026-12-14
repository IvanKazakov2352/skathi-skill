# Perlin

> Perlin's improved gradient noise: quintic fade, 0 at every integer lattice point. 2D: 4 corners, 8 `pcg`; 3D: 8 corners, 24 `pcg`. Range [-1, 1].

Source: https://skathi.land/shaders/perlin/

- Kind: Struct (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

struct Perlin : INoise, INoise3
{
    /// Perlin noise at p, in [-1, 1]; 0 at integer points.
    static float at(float2 p);
    /// (value, d/dx, d/dy), analytic.
    static float3 derivatives(float2 p);
    /// Perlin noise that repeats every `period` cells (rounded, at least 1) on each axis.
    static float tiled(float2 p, float2 period);
    /// (value, d/dx, d/dy) of `tiled`.
    static float3 tiledDerivatives(float2 p, float2 period);
    /// 3D Perlin noise at p, in [-1, 1]; 0 at integer points.
    static float at(float3 p);
    /// (value, d/dx, d/dy, d/dz), analytic.
    static float4 derivatives(float3 p);
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2, float3` | The point, in lattice cells. |
| `period` | `float2` | Cells after which `tiled` repeats on each axis, rounded, at least 1. |

Returns: [-1, 1], 0 at every integer point. 2D reaches about ±1; 3D stays within about ±0.8 in practice.

## Behavior

- Cost: 2D reads 4 corners (8 `pcg`), 3D 8 corners (24 `pcg`).
- The quintic fade makes the second derivative continuous, so normals from `derivatives` show no grid creases.
- The values are not clamped: they stay inside the range by construction.

## Examples

### A seamless 4 x 4-cell tile

```slang
import sk;
import sk.noise;

[SkEffect("perlin-tile")]
struct PerlinTile : IEffect
{
    float4 shade(EffectInput input)
    {
        float v = Perlin.tiled(input.local * 4.0, float2(4.0, 4.0)) * 0.5 + 0.5;
        return float4(v, v, v, 1.0) * input.coverage;
    }
};
```

## Related

- [Simplex](simplex.md)
- [ValueNoise](value-noise.md)
- [INoise](i-noise.md)
- [fbm](fbm.md)
