# IEasing

> An easing as a value: `float at(float t)`. `CubicBezier`, `Steps`, `LinearStops` and `Spring` implement it.

Source: https://skathi.land/shaders/i-easing/

- Kind: Interface (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
import sk.ease;

interface IEasing
{
    float at(float t);
};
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
