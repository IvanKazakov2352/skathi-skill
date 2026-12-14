# dropShadow

> The opacity of a blurred shadow at a signed distance, matching CSS `box-shadow` (sigma = blur / 2), outside or inset.

Source: https://skathi.land/shaders/drop-shadow/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

/// A drop shadow's opacity at signed distance `sd` (pixels, negative inside) from the shape that casts it, blurred like CSS `box-shadow`: sigma = blur / 2. 0.5 on the edge. Range [0, 1]. Exact along straight edges; offset or spread the shape by moving or inflating `sd`.
float dropShadow(float sd, float blur);
/// An inset shadow's opacity at signed distance `sd` inside a shape: what `box-shadow: inset` with this blur casts from the edge, 0.5 on it, fading in. Range [0, 1]; multiply by coverage.
float innerShadow(float sd, float blur);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `sd` | `float` | Signed distance in pixels from the shape casting it, negative inside. Move or inflate it for offset and spread. |
| `blur` | `float` | The CSS blur radius in pixels; the Gaussian's sigma is half of it. |

Returns: [0, 1], 0.5 on the edge. Multiply your shadow colour by it.

## Behavior

- Exact along straight edges, as CSS defines it: the Gaussian integrated across the edge (the error function). Rounded corners follow the distance, which is within a few per cent of a browser's.
- A drop shadow outside the element needs room: an `[SkBleed]` of `blur` plus the offset.

## Examples

### A shadow under a card

```slang
import sk;
import sk.light;

[SkEffect("card-shadow")]
struct CardShadow : IEffect
{
    [SkLength] [SkBleed] [SkDefault("24")] float blur;

    float4 shade(EffectInput input)
    {
        float shadow = dropShadow(input.sd - 2.0, blur) * 0.35;   // a 2 px spread
        float4 card = float4(1.0, 1.0, 1.0, 1.0) * input.coverage;
        return sk_over(float4(0.0, 0.0, 0.0, shadow), card);
    }
};
```

## Related

- [edgeOcclusion](edge-occlusion.md)
- [[SkBleed]](sk-bleed.md)
