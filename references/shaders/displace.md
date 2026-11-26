# displace

> The source read at a displaced point: by an offset in pixels, or by a normal's tilt times a depth, as a normal-mapped pane of glass bends it.

Source: https://skathi.land/shaders/displace/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 displace<S : ISampler>(S src, float2 px, float2 offset);
float4 displace<S : ISampler>(S src, float2 px, float3 normal, float depth);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `src` | `S : ISampler` | What to read: `Backdrop(input)`, `RawBackdrop(input)`, `Content(input)`, `History(input)` or `Image(texture)`. |
| `px` | `float2` | Where, in the source's pixels: `input.px` for the element's samplers. |
| `offset` | `float2` | Pixels to move the read by: a `curl` field, `refractionOffset`. |
| `normal, depth` | `float3, float` | A unit normal (z towards the viewer) and the pixels a full tilt moves the read. |

Returns: Premultiplied RGBA.

## Behavior

- Cost: 1 read. Reach: the largest offset plus 1 px; for the normal form, `depth + 1`.

## Examples

### Ripples from a noise

```slang
import sk;
import sk.noise;
import sk.sample;

[SkEffect("heat-haze")]
struct HeatHaze : IEffect
{
    [SkLength] [SkBackdropReach] [SkDefault("5")] float reach;
    [SkAnimated] [SkDefault("1")] float speed;

    float4 shade(EffectInput input)
    {
        float3 n = Simplex.derivatives(input.px / 30.0 + float2(0.0, input.time * speed));
        return displace(RawBackdrop(input), input.px, n.yz * 2.0) * input.coverage;
    }
};
```

## Related

- [dispersion](dispersion.md)
- [refractionOffset](refraction-offset.md)
- [curl](curl.md)
