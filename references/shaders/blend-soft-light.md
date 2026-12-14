# Blend.SoftLight

> CSS `mix-blend-mode: soft-light`: the W3C soft-light, a gentler hard-light.

Source: https://skathi.land/shaders/blend-soft-light/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Blend
struct SoftLight : IBlendMode
{
    static float3 apply(float3 below, float3 above);
}
```

## Behavior

- A backdrop below 0 reads as 0 under the formula's square root.

## Examples

### Usage

```slang
float4 r = blend<Blend.SoftLight>(below, above);
float3 b = Blend.SoftLight.apply(cb, cs);   // B(Cb, Cs) on straight colours
```

## Related

- [blend](blend.md)
- [IBlendMode](i-blend-mode.md)
