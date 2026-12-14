# IBlendMode

> A separable or non-separable blend function, B(Cb, Cs) in the spec: straight (not premultiplied) colours in, the blended colour out.

Source: https://skathi.land/shaders/i-blend-mode/

- Kind: Interface (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

interface IBlendMode
{
    /// The blended colour of `above` (the source) over `below` (the backdrop), straight rgb.
    static float3 apply(float3 below, float3 above);
}
```

## Behavior

- Write your own mode as a struct with a static `apply` and pass it to `blend`: the compositing around it stays the spec's.
- Values above 1 pass through the separable formulas unchanged except where the formula is bounded: `color-dodge` and `color-burn` stop at 0 and 1, `soft-light` reads a backdrop below 0 as 0 under its square root, and the four non-separable modes clip into 0..1.

## Examples

### A mode of your own: average

```slang
import sk;
import sk.blend;

struct Average : IBlendMode
{
    static float3 apply(float3 below, float3 above) { return 0.5 * (below + above); }
};

[SkEffect("average-tint")]
[SkBackdrop]
struct AverageTint : IEffect
{
    [SkColor] [SkDefault("#3d7fff")] float4 tint;

    float4 shade(EffectInput input)
    {
        return blend<Average>(input.backdrop, sk_premultiply(tint));
    }
};
```

## Related

- [blend](blend.md)
