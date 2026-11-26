# curl

> Curl noise: the rotated gradient of a noise or of its `fbm`, a divergence-free 2D flow for advection and warps that never bunch up.

Source: https://skathi.land/shaders/curl/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float2 curl<N : INoise>(float2 p);
float2 curl<N : INoise>(float2 p, float octaves, float lacunarity = 2.0, float gain = 0.5);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in noise cells: scale `input.px` by one over the feature size. |
| `octaves` | `float` | Layers summed, up to `MAX_OCTAVES` (8); a fraction fades the last one in. Default: `5.0`. |
| `lacunarity` (optional) | `float` | How much finer each layer is than the last. Default: `2.0`. |
| `gain` (optional) | `float` | How much weaker each layer is than the last. Default: `0.5`. |

Returns: (dN/dy, −dN/dx), per noise cell. Magnitude 0 to about 8 for one octave; scale it to taste.

## Behavior

- Divergence-free by construction: the flow neither gathers nor thins out what it moves. The test suite checks the divergence is zero to rounding.
- Cost: the noise's `derivatives`, once per octave; no finite differences.
- Its scale is per noise cell: divide by the cell size in pixels before using it as a pixel offset, or normalise it.

## Examples

### Content stirred by a flow

```slang
import sk;
import sk.noise;
import sk.sample;

[SkEffect("stir")]
[SkContent]
struct Stir : IEffect
{
    [SkLength] [SkDefault("6")] float strength;
    [SkAnimated] [SkDefault("0.2")] float speed;

    float4 shade(EffectInput input)
    {
        float2 flow = curl<Simplex>(input.px / 80.0 + float2(input.time * speed, 0.0), 3.0);
        return displace(Content(input), input.px, flow * strength / 8.0);
    }
};
```

## Related

- [warp](warp.md)
- [Simplex](simplex.md)
- [displace](displace.md)
