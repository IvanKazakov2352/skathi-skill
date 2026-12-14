# Blend.Difference

> CSS `mix-blend-mode: difference`: B = |Cb − Cs|.

Source: https://skathi.land/shaders/blend-difference/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Blend
struct Difference : IBlendMode
{
    static float3 apply(float3 below, float3 above);
}
```

## Examples

### Usage

```slang
float4 r = blend<Blend.Difference>(below, above);
float3 b = Blend.Difference.apply(cb, cs);   // B(Cb, Cs) on straight colours
```

## Related

- [blend](blend.md)
- [IBlendMode](i-blend-mode.md)
