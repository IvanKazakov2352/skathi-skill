# safeAtan2

> `atan2(y, x)` in [-π, π] that is 0 at (0, 0) and ignores the sign of a zero, where the built-in is undefined or differs between GPUs.

Source: https://skathi.land/shaders/safe-atan2/

- Kind: Function (sk.math)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.math;

float safeAtan2(float y, float x);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `y` | `float` | The vertical component. |
| `x` | `float` | The horizontal component. |

Returns: [−π, π]; 0 at (0, 0). A zero of either sign counts as +0, so (0, −1) is π and (1, ±0) is π/2.

## Behavior

- The built-in `atan2(0, 0)` is undefined in HLSL, Metal and WGSL, and Metal's fast maths can flip the sign of the result when `x` is −0. Use this one for angles of points that can sit at a centre or on an axis.
- Cost: one `atan` and a few comparisons.

## Examples

### A conic sweep around the element's centre

```slang
import sk;
import sk.math;

[SkEffect("conic")]
struct Conic : IEffect
{
    float4 shade(EffectInput input)
    {
        float2 d = input.px - input.size * 0.5;
        float t = safeAtan2(d.x, -d.y) / SK_TAU + 0.5;
        return float4(t, t, t, 1.0) * input.coverage;
    }
};
```

## Related

- [floorMod](floor-mod.md)
