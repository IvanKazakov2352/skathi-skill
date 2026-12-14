# Blend.Darken

> CSS `mix-blend-mode: darken`: B = min(Cb, Cs) per channel.

Source: https://skathi.land/shaders/blend-darken/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Blend
struct Darken : IBlendMode
{
    static float3 apply(float3 below, float3 above);
}
```

## Examples

### Usage

```slang
float4 r = blend<Blend.Darken>(below, above);
float3 b = Blend.Darken.apply(cb, cs);   // B(Cb, Cs) on straight colours
```

## Related

- [blend](blend.md)
- [IBlendMode](i-blend-mode.md)
