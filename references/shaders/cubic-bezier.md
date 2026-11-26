# CubicBezier

> CSS `cubic-bezier(x1, y1, x2, y2)` and the keywords `ease`, `ease-in`, `ease-out` and `ease-in-out`.

Source: https://skathi.land/shaders/cubic-bezier/

- Kind: Struct (sk.ease)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
CubicBezier(float x1, float y1, float x2, float y2);
static CubicBezier CubicBezier.ease();        // cubic-bezier(0.25, 0.1, 0.25, 1)
static CubicBezier CubicBezier.easeIn();      // cubic-bezier(0.42, 0, 1, 1)
static CubicBezier CubicBezier.easeOut();     // cubic-bezier(0, 0, 0.58, 1)
static CubicBezier CubicBezier.easeInOut();   // cubic-bezier(0.42, 0, 0.58, 1)
float at(float t);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x1, x2` | `float` | Clamped to 0..1, as CSS requires. |
| `y1, y2` | `float` | Any value: outside 0..1 the curve overshoots. |

## Behavior

- `at` solves x(s) = t with ten safeguarded Newton steps (bisection where a step would leave its bracket), a fixed count: the x residual is below 2e-6 for any x1, x2, and the result matches a float64 solve within 1e-5.
- Outside 0..1 the curve continues along its end tangents, as CSS Easing defines for an overshooting input.
- Where x1 or x2 is 0 or 1 the curve is vertical at an end; values there are as exact as float precision of t allows.

## Examples

### A click ripple timed with ease-out

```slang
import sk;
import sk.ease;
import sk.sdf;

[SkEffect("click-ripple")]
struct ClickRipple : IEffect
{
    [SkColor] [SkDefault("#ffffff60")] float4 tint;
    // The time and place of the last click, written from JS: performance.now() / 1000 and 0..1.
    [SkAnimatedFor(0.6)] [SkDefault("-100")] float clickedAt;
    [SkDefault("0.5 0.5")] float2 origin;

    float4 shade(EffectInput input)
    {
        float t = progress(input.time, clickedAt, 0.6);
        float reach = length(input.size);
        float radius = CubicBezier.easeOut().at(t) * reach;
        float d = Sdf.circle(input.px - origin * input.size, radius);
        float fade = 1.0 - easeInQuad(t);
        float a = Sdf.coverage(d) * fade * (t < 1.0 ? 1.0 : 0.0);
        return sk_premultiply(tint) * a;
    }
};
```

## Related

- [IEasing](i-easing.md)
- [progress](progress.md)
