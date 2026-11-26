# Simplex

> Simplex noise in 2D and 3D: fewer corners than Perlin, no axis-aligned artefacts, analytic derivatives, and flow noise that swirls in place.

Source: https://skathi.land/shaders/simplex/

- Kind: Struct (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Simplex : INoise, INoise3
{
    static float at(float2 p);
    static float3 derivatives(float2 p);
    static float flow(float2 p, float angle);
    static float3 flowDerivatives(float2 p, float angle);
    static float at(float3 p);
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
