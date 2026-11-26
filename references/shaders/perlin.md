# Perlin

> Perlin's improved gradient noise in 2D and 3D, with analytic derivatives and a tiling form.

Source: https://skathi.land/shaders/perlin/

- Kind: Struct (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Perlin : INoise, INoise3
{
    static float at(float2 p);
    static float3 derivatives(float2 p);                     // (value, d/dx, d/dy)
    static float tiled(float2 p, float2 period);
    static float3 tiledDerivatives(float2 p, float2 period);
    static float at(float3 p);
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
