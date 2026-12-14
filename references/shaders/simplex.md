# Simplex

> Simplex noise (Perlin 2001) on a triangle (2D) or tetrahedron (3D) lattice: fewer corners than Perlin's, no axis-aligned artefacts. 2D: 3 corners, 6 `pcg`; 3D: 4 corners, 12. Range [-1, 1].

Source: https://skathi.land/shaders/simplex/

- Kind: Struct (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

struct Simplex : INoise, INoise3
{
    /// Simplex noise at p, in [-1, 1].
    static float at(float2 p);
    /// (value, d/dx, d/dy), analytic.
    static float3 derivatives(float2 p);
    /// Flow noise (Perlin and Neyret): simplex noise whose gradients turn by `angle` radians, half of them each way, so the pattern swirls in place. Periodic in `angle` over 2π.
    static float flow(float2 p, float angle);
    /// (value, d/dx, d/dy) of `flow`.
    static float3 flowDerivatives(float2 p, float angle);
    /// 3D simplex noise at p, in [-1, 1].
    static float at(float3 p);
    /// (value, d/dx, d/dy, d/dz), analytic.
    static float4 derivatives(float3 p);
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2, float3` | The point, in lattice cells. |
| `angle` | `float` | How far `flow` turns the gradients, in radians; periodic over 2π. Drive it with `input.time`. |

Returns: [-1, 1]. 2D reaches about ±1; 3D stays within about ±0.8 in practice.

## Behavior

- Cost: 2D reads 3 corners (6 `pcg`), 3D 4 corners (12 `pcg`): the cheapest gradient noise here.
- `flow` (Perlin and Neyret's flow noise) turns half the gradients one way and half the other, so the pattern churns without drifting; animating `p` instead slides it.

## Examples

### A churning surface

```slang
import sk;
import sk.noise;

[SkEffect("churn")]
struct Churn : IEffect
{
    [SkColor] [SkDefault("#3a7bd5")] float4 tint;
    [SkAnimated] [SkDefault("1.5")] float speed;

    float4 shade(EffectInput input)
    {
        float v = Simplex.flow(input.px / 40.0, input.time * speed);
        return sk_premultiply(float4(tint.rgb * (0.8 + 0.2 * v), tint.a)) * input.coverage;
    }
};
```

## Related

- [Perlin](perlin.md)
- [ValueNoise](value-noise.md)
- [curl](curl.md)
- [fbm](fbm.md)
