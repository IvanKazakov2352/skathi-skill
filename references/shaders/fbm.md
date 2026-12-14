# fbm

> Fractal Brownian motion: layers of a noise, each finer and weaker, normalised so the range stays that of the noise. 2D and 3D.

Source: https://skathi.land/shaders/fbm/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

/// Fractal Brownian motion: `octaves` layers of `N`, each `lacunarity` times finer and `gain` times weaker, divided by the sum of the weights so the range stays [-1, 1]. A fractional octave count fades the last layer in. At most `MAX_OCTAVES` (8); cost is octaves x `N`.
float fbm<N : INoise>(float2 p, float octaves = 5.0, float lacunarity = 2.0, float gain = 0.5);
/// `fbm` over space: animate a 2D pattern with `float3(p, time)`. Range [-1, 1].
float fbm<N : INoise3>(float3 p, float octaves = 5.0, float lacunarity = 2.0, float gain = 0.5);
/// `fbm` with its gradient: (value, d/dx, d/dy), for `curl` of a fractal and for normals.
float3 fbmDerivatives<N : INoise>(float2 p, float octaves = 5.0, float lacunarity = 2.0, float gain = 0.5);
/// The most octaves `fbm`, `turbulence` and `ridged` sum; more are ignored.
static const int MAX_OCTAVES = 8;
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in noise cells: scale `input.px` by one over the feature size. |
| `octaves` (optional) | `float` | Layers summed, up to `MAX_OCTAVES` (8); a fraction fades the last one in. Default: `5.0`. |
| `lacunarity` (optional) | `float` | How much finer each layer is than the last. Default: `2.0`. |
| `gain` (optional) | `float` | How much weaker each layer is than the last. Default: `0.5`. |

Returns: [-1, 1], the sum divided by its weights; `fbmDerivatives` returns (value, d/dx, d/dy).

## Behavior

- Cost: `octaves` × the noise, at most 8. The loop has a fixed bound, so the compiler unrolls it and the shader never branches on the count.
- Each layer is rotated by about 37° and shifted, so the lattices of the layers never line up into a grid.
- A fractional `octaves` fades the last layer in: animate the detail without popping.
- `fbm<Perlin>(float3(p, input.time * 0.2))` animates a 2D pattern without sliding it.

## Examples

### Drifting smoke

```slang
import sk;
import sk.noise;

[SkEffect("smoke")]
struct Smoke : IEffect
{
    [SkColor] [SkDefault("#ffffff")] float4 tint;
    [SkAnimated] [SkDefault("0.15")] float speed;

    float4 shade(EffectInput input)
    {
        float v = fbm<Simplex>(float3(input.px / 90.0, input.time * speed), 5.0) * 0.5 + 0.5;
        return sk_premultiply(float4(tint.rgb, tint.a * v * v)) * input.coverage;
    }
};
```

## Related

- [turbulence](turbulence.md)
- [ridged](ridged.md)
- [warp](warp.md)
- [INoise](i-noise.md)
