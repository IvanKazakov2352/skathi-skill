# Blend.Lighten

> CSS `mix-blend-mode: lighten`: B = max(Cb, Cs) per channel.

Source: https://skathi.land/shaders/blend-lighten/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Blend
struct Lighten : IBlendMode
{
    static float3 apply(float3 below, float3 above);
}
```

## Examples

### Usage

```slang
float4 r = blend<Blend.Lighten>(below, above);
float3 b = Blend.Lighten.apply(cb, cs);   // B(Cb, Cs) on straight colours
```

## Related

- [blend](blend.md)
- [IBlendMode](i-blend-mode.md)
