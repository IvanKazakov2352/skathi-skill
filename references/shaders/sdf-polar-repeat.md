# Sdf.polarRepeat

> The point turned into the nearest of `count` equal sectors around the origin, the first straight up.

Source: https://skathi.land/shaders/sdf-polar-repeat/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float2 polarRepeat(float2 p, int count);
```

## Behavior

- Draw one copy above the origin (`Sdf.circle(q - float2(0.0, -r), 4.0)`) to get `count` of them round it.

## Examples

### A ring of dots

```slang
import sk;
import sk.sdf;

[SkEffect("dot-ring")]
struct DotRing : IEffect
{
    [SkLength] [SkDefault("4")] float dot;

    float4 shade(EffectInput input)
    {
        float2 p = input.px - input.size * 0.5;
        float r = min(input.size.x, input.size.y) * 0.5 - dot - 1.0;
        float2 q = Sdf.polarRepeat(p, 12);
        float d = Sdf.circle(q - float2(0.0, -r), dot);
        return float4(1.0, 1.0, 1.0, 1.0) * Sdf.coverage(d);
    }
};
```
