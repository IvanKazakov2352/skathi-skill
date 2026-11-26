# remap

> `x` mapped linearly from one range to another, unclamped; `remapClamped` holds the result in the target range.

Source: https://skathi.land/shaders/remap/

- Kind: Function (sk.math)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float remap(float x, float from0, float from1, float to0, float to1);
float remapClamped(float x, float from0, float from1, float to0, float to1);
// and per component on float2, float3 and float4
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `float` | The value. |
| `from0, from1` | `float` | The source range; either order. |
| `to0, to1` | `float` | The target range; either order. |

## Behavior

- An empty source range (`from0 == from1`) maps everything to `to0` instead of dividing by zero.
- `remapClamped(x, a, b, 0.0, 1.0)` is `linearstep(a, b, x)` from `sk.ease`.

## Examples

### A horizontal fade across the element

```slang
import sk;
import sk.math;

[SkEffect("edge-fade")]
struct EdgeFade : IEffect
{
    [SkLength] [SkDefault("24")] float fade;

    float4 shade(EffectInput input)
    {
        float a = remapClamped(input.px.x, 0.0, fade, 0.0, 1.0);
        return float4(1.0, 1.0, 1.0, 1.0) * a;
    }
};
```

## Related

- [linearstep](linearstep.md)
