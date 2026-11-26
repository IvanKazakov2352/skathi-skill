# catmullRom

> Bicubic resampling: `catmullRom` is sharp (9 bilinear reads), `bspline` smooth and never overshoots (4 reads).

Source: https://skathi.land/shaders/catmull-rom/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 catmullRom<S : ISampler>(S src, float2 px);
float4 bspline<S : ISampler>(S src, float2 px);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `src` | `S : ISampler` | What to read: `Backdrop(input)`, `RawBackdrop(input)`, `Content(input)`, `History(input)` or `Image(texture)`. |
| `px` | `float2` | Any point, not only a texel centre: the use is resampling between texels. |

Returns: Premultiplied RGBA. Catmull-Rom can overshoot near edges; its negative results are clamped to 0.

## Behavior

- Cost: 9 and 4 reads. Reach: 2 px.
- Worth it on sources with one texel per pixel: `RawBackdrop`, `Content`, `History`, `Image`. The blurred `Backdrop` comes from a smaller pyramid level, so a bicubic read of it adds nothing a bilinear one lacks.
- Catmull-Rom on a texel centre returns that texel exactly; B-spline softens it slightly by design.

## Examples

### An image scaled up sharply

```slang
import sk;
import sk.sample;

[SkEffect("upscale")]
struct Upscale : IEffect
{
    SkTexture image;

    float4 shade(EffectInput input)
    {
        float2 texel = input.local * float2(64.0, 64.0);   // a 64 x 64 image across the element
        return catmullRom(Image(image), texel) * input.coverage;
    }
};
```

## Related

- [sharpen](sharpen.md)
- [ISampler](i-sampler.md)
