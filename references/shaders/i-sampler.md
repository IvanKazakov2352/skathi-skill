# ISampler

> What a kernel reads: premultiplied RGBA at a point in its own pixel space, bilinear. One struct per engine source and one for textures.

Source: https://skathi.land/shaders/i-sampler/

- Kind: Interface (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sample;

/// Something kernels sample: RGBA at a point in its own pixel space, filtered bilinearly.
interface ISampler
{
    /// The source at `px`, filtered bilinearly between texels.
    float4 at(float2 px);
    /// Where texel centres sit: at `texelOffset() + k` for whole k. Bicubic kernels align to it.
    float2 texelOffset();
}
/// The backdrop, blurred to `[SkBackdropRadius]` (`input.backdropAtPx`): a lower-resolution pyramid level when blurred, so bicubic kernels are pointless on it.
struct Backdrop : ISampler
{
    __init(EffectInput input);
    float4 at(float2 px);
    float2 texelOffset();
}
/// The untouched backdrop, one texel per device pixel (`input.rawBackdropAtPx`).
struct RawBackdrop : ISampler
{
    __init(EffectInput input);
    float4 at(float2 px);
    float2 texelOffset();
}
/// The page alone, without native layers under it (`input.pageBackdropAtPx`), one texel per pixel.
struct PageBackdrop : ISampler
{
    __init(EffectInput input);
    float4 at(float2 px);
    float2 texelOffset();
}
/// The element's own painting (`[SkContent]`, `input.contentAtPx`).
struct Content : ISampler
{
    __init(EffectInput input);
    float4 at(float2 px);
    float2 texelOffset();
}
/// The effect's state as the last step stored it (`[SkHistory]`, `input.historyAtPx`): raw values, not premultiplied, which the kernels filter the same way.
struct History : ISampler
{
    __init(EffectInput input);
    float4 at(float2 px);
    float2 texelOffset();
}
/// An `SkTexture` in its own texels: `px` 0..size across the image, clamped to its edge, or repeating with `repeat`. Its `[SkDefault]` colour while it is missing.
struct Image : ISampler
{
    __init(SkTexture texture, bool repeat = false);
    float4 at(float2 px);
    float2 texelOffset();
}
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
