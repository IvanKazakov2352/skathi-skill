# Blend.HardLight

> CSS `mix-blend-mode: hard-light`: multiply where Cs ≤ 0.5, screen above.

Source: https://skathi.land/shaders/blend-hard-light/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Blend
struct HardLight : IBlendMode
{
    static float3 apply(float3 below, float3 above);
}
```

## Examples

### Usage

```slang
float4 r = blend<Blend.HardLight>(below, above);
float3 b = Blend.HardLight.apply(cb, cs);   // B(Cb, Cs) on straight colours
```

## Related

- [blend](blend.md)
- [IBlendMode](i-blend-mode.md)
