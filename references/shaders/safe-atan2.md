# safeAtan2

> The angle of the point (x, y) in radians, as `atan2(y, x)`, but 0 at the origin and the same on every GPU.

Source: https://skathi.land/shaders/safe-atan2/

- Kind: Function (sk.math)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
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
