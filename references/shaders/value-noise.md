# ValueNoise

> Value noise: random values at the lattice points, quintic blend. Cheaper than gradient noise and blockier. 2D: 8 `pcg`; 3D: 24. Range [-1, 1].

Source: https://skathi.land/shaders/value-noise/

- Kind: Struct (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

struct ValueNoise : INoise, INoise3
{
    /// Value noise at p, in [-1, 1].
    static float at(float2 p);
    /// (value, d/dx, d/dy), analytic.
    static float3 derivatives(float2 p);
    /// Value noise that repeats every `period` cells (rounded, at least 1) on each axis.
    static float tiled(float2 p, float2 period);
    /// (value, d/dx, d/dy) of `tiled`.
    static float3 tiledDerivatives(float2 p, float2 period);
    /// 3D value noise at p, in [-1, 1].
    static float at(float3 p);
    /// (value, d/dx, d/dy, d/dz), analytic.
    static float4 derivatives(float3 p);
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2, float3` | The point, in lattice cells. |
| `period` | `float2` | Cells after which `tiled` repeats, rounded, at least 1. |

Returns: [-1, 1], reaching about ±1 in 2D and 3D.

## Behavior

- Cost: 2D 4 corners (8 `pcg`), 3D 8 corners (24 `pcg`).

## Examples

### Soft clouds

```slang
import sk;
import sk.noise;

[SkEffect("clouds")]
struct Clouds : IEffect
{
    float4 shade(EffectInput input)
    {
        float v = fbm<ValueNoise>(input.px / 120.0, 6.0) * 0.5 + 0.5;
        return float4(v, v, v, v) * input.coverage;
    }
};
```

## Related

- [Perlin](perlin.md)
- [Simplex](simplex.md)
- [hash](hash.md)
