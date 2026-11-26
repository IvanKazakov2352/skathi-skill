# IBlendMode

> A blend function B(Cb, Cs) on straight colours: what `blend<M>` is specialised for.

Source: https://skathi.land/shaders/i-blend-mode/

- Kind: Interface (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
interface IBlendMode
{
    static float3 apply(float3 below, float3 above);
};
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
