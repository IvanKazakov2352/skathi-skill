# heightNormal

> The unit normal of a height field you can evaluate anywhere, by central differences: for a relief computed in the shader.

Source: https://skathi.land/shaders/height-normal/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

/// A unit normal of a height field at p by central differences `step` pixels apart (4 calls).
float3 heightNormal<H : IHeightField>(H field, float2 p, float step = 1.0, float strength = 1.0);
/// A height function of a point in pixels, for `heightNormal`: a struct with `height`.
interface IHeightField
{
    float height(float2 p);
}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `field` | `H : IHeightField` | A struct with `height(p)`, in height units at a point in pixels. |
| `p` | `float2` | The point, in pixels. |
| `step` (optional) | `float` | The difference step, in pixels. Default: `1.0`. |
| `strength` (optional) | `float` | Multiplies the slope. Default: `1.0`. |

Returns: A unit normal.

## Behavior

- Cost: 4 calls of `height`. Safe in branches and loops, unlike `screenNormal`.

## Examples

### A dome lit from the side

```slang
import sk;
import sk.light;

struct Dome : IHeightField
{
    float2 center;
    float radius;
    float height(float2 p) { float d = length(p - center) / radius; return d < 1.0 ? sqrt(1.0 - d * d) * radius : 0.0; }
};

[SkEffect("dome")]
struct DomeEffect : IEffect
{
    float4 shade(EffectInput input)
    {
        Dome dome = { input.size * 0.5, min(input.size.x, input.size.y) * 0.4 };
        float3 n = heightNormal(dome, input.px);
        float lit = wrapLambert(n, normalize(float3(-1.0, -0.5, 1.0)), 0.3);
        return float4(lit, lit, lit, 1.0) * input.coverage;
    }
};
```

## Related

- [normalFromSlope](screen-normal.md)
