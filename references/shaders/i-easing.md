# IEasing

> An easing: progress in, eased progress out. 0 maps to 0 and 1 to 1 for every curve here except `Spring`, whose input is seconds.

Source: https://skathi.land/shaders/i-easing/

- Kind: Interface (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.ease;

interface IEasing
{
    float at(float t);
}
```

## Behavior

- Take an `IEasing` in your own helpers to let callers choose the curve; it specialises at compile time.
- There is no separate `ease<E>(t)`: an easing with parameters needs a value, and `e.at(t)` is that call.

## Examples

### A fade-in with the curve as a parameter of your own helper

```slang
import sk;
import sk.ease;

float fadeIn<E : IEasing>(E curve, float time, float start, float seconds)
{
    return curve.at(progress(time, start, seconds));
}

[SkEffect("fade-in")]
struct FadeIn : IEffect
{
    [SkAnimatedFor(0.8)] [SkDefault("0")] float shownAt;

    float4 shade(EffectInput input)
    {
        float a = fadeIn(CubicBezier.ease(), input.time, shownAt, 0.8);
        return float4(1.0, 1.0, 1.0, 1.0) * a;
    }
};
```

## Related

- [CubicBezier](cubic-bezier.md)
- [Steps](steps.md)
- [LinearStops](linear-stops.md)
- [Spring](spring.md)
