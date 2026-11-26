# ValueNoise

> Value noise: random heights at the lattice points blended smoothly. Blockier than gradient noise, and the cheapest base for a fractal.

Source: https://skathi.land/shaders/value-noise/

- Kind: Struct (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct ValueNoise : INoise, INoise3
{
    static float at(float2 p);
    static float3 derivatives(float2 p);
    static float tiled(float2 p, float2 period);
    static float3 tiledDerivatives(float2 p, float2 period);
    static float at(float3 p);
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
