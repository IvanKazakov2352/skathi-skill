# remap

> `x` mapped linearly from one range to another, unclamped; `remapClamped` holds the result in the target range.

Source: https://skathi.land/shaders/remap/

- Kind: Function (sk.math)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.math;

/// `x` mapped linearly from [from0, from1] to [to0, to1], unclamped. An empty source range (from0 == from1) maps everything to `to0`.
float remap(float x, float from0, float from1, float to0, float to1);
/// Per component `remap`.
vector<float, N> remap<let N : int>(vector<float, N> x, vector<float, N> from0, vector<float, N> from1, vector<float, N> to0, vector<float, N> to1);
/// `remap`, with the result held inside [to0, to1] (either order).
float remapClamped(float x, float from0, float from1, float to0, float to1);
/// Per component `remapClamped`.
vector<float, N> remapClamped<let N : int>(vector<float, N> x, vector<float, N> from0, vector<float, N> from1, vector<float, N> to0, vector<float, N> to1);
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
