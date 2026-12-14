# displace

> The source displaced by `offset` pixels: compose with a field (`curl`, noise) or with `refractionOffset` from `sk.light`. 1 read.

Source: https://skathi.land/shaders/displace/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sample;

/// The source displaced by `offset` pixels: compose with a field (`curl`, noise) or with `refractionOffset` from `sk.light`. 1 read.
float4 displace<S : ISampler>(S src, float2 px, float2 offset);
/// The source displaced by a unit normal's tilt times `depth` pixels, as a normal-mapped pane of glass bends it. 1 read, at most `depth` + 1 away.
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
