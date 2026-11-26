# ISampler

> What a kernel reads: premultiplied RGBA at a point in its own pixel space, bilinear. One struct per engine source and one for textures.

Source: https://skathi.land/shaders/i-sampler/

- Kind: Interface (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
import sk.sample;

interface ISampler
{
    float4 at(float2 px);
    float2 texelOffset();
}

struct Backdrop : ISampler     { __init(EffectInput input); }  // blurred to [SkBackdropRadius]
struct RawBackdrop : ISampler  { __init(EffectInput input); }  // unblurred, one texel per pixel
struct PageBackdrop : ISampler { __init(EffectInput input); }  // the page without native layers
struct Content : ISampler      { __init(EffectInput input); }  // [SkContent]
struct History : ISampler      { __init(EffectInput input); }  // [SkHistory], raw values
struct Image : ISampler        { __init(SkTexture texture, bool repeat = false); }
```

## Behavior

- Element samplers take device pixels of the element, `input.px` space, whose texel centres sit at half pixels; `Image` takes texels of the image, 0 to its size.
- Every kernel is linear in premultiplied colour: transparent pixels contribute nothing, and a fully transparent neighbourhood gives exactly 0, never a NaN.
- `History` holds whatever the effect stored, not premultiplied colour; the kernels filter it the same way.
- A read past `[SkBackdropReach]` is clamped to the edge of what the engine copied, so a blur at the rim smears the edge texel outwards instead of fading to black. Give the reach from the kernel's `…Reach` helper to read the real pixels.

## Examples

### One kernel over two sources

```slang
import sk;
import sk.sample;

[SkEffect("soft-copy")]
[SkContent]
struct SoftCopy : IEffect
{
    [SkLength] [SkBackdropReach] [SkDefault("6")] float reach;

    float4 shade(EffectInput input)
    {
        float4 under = gaussian<Gaussian9>(RawBackdrop(input), input.px);
        float4 over = gaussian<Gaussian5>(Content(input), input.px);
        return sk_over(under, over);
    }
};
```

## Related

- [gaussian](gaussian.md)
- [uvToPx](uv-to-px.md)
- [[SkBackdropReach]](sk-backdrop-reach.md)
