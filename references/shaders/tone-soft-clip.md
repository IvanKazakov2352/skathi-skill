# softClip

> Identity up to `knee`, then an exponential roll-off that meets it with slope 1 and approaches `limit` without reaching it.

Source: https://skathi.land/shaders/tone-soft-clip/

- Kind: Function (sk.tone)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float softClip(float x, float knee, float limit);
vector<float, N> softClip(vector<float, N> x, float knee, float limit);
SoftClip(float knee, float limit);   // the same as an ITone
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
