# dropShadow

> The opacity of a blurred shadow at a signed distance, matching CSS `box-shadow` (sigma = blur / 2), outside or inset.

Source: https://skathi.land/shaders/drop-shadow/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float dropShadow(float sd, float blur);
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
