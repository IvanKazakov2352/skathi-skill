# softClip

> Identity up to `knee`, then an exponential roll-off that meets it with slope 1 and approaches `limit` without reaching it.

Source: https://skathi.land/shaders/tone-soft-clip/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

/// Identity up to `knee`, then an exponential roll-off that meets it with slope 1 and approaches `limit` without reaching it. Below `knee` any sign passes through. With `limit` <= `knee` it is `min(x, limit)`.
float softClip(float x, float knee, float limit);
/// Per component `softClip`.
vector<float, N> softClip<let N : int>(vector<float, N> x, float knee, float limit);
/// `softClip` as a tone curve.
struct SoftClip : ITone
{
    float knee;
    float limit;
    __init(float knee, float limit);
    float at(float x);
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `x` | `float` | Any value; below `knee` every sign passes through. |
| `knee` | `float` | Where the roll-off starts. |
| `limit` | `float` | What the roll-off approaches. With `limit` <= `knee` it is `min(x, limit)`. |

Returns: Below `limit`, continuous with a continuous slope.

## Behavior

- The curve for HDR output: light up to the knee is untouched, brighter light is compressed into the headroom left, so highlights keep their order instead of flattening at a cut.

## Examples

### Glass over HDR video that keeps its highlights

```slang
import sk;
import sk.tone;

[SkEffect("hdr-glass")]
[SkBackdropLinear]
struct HdrGlass : IEffect
{
    [SkLength] [SkBackdropRadius] [SkDefault("16")] float radius;
    [SkDefault("-0.3")] [SkRange(-2.0, 2.0)] float stops;

    float4 shade(EffectInput input)
    {
        float4 light = input.backdrop;
        float3 straight = exposure(light.rgb / max(light.a, 1e-4), stops);
        return float4(softClip(straight, 1.5, 5.0) * light.a, light.a);
    }
};
```

## Related

- [[SkBackdropLinear]](sk-backdrop-linear.md)
- [exposure](exposure.md)
