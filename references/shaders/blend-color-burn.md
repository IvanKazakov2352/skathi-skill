# Blend.ColorBurn

> CSS `mix-blend-mode: color-burn`: B = 1 − min(1, (1 − Cb) / Cs); 1 where Cb is 1, 0 where Cs is 0.

Source: https://skathi.land/shaders/blend-color-burn/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Blend
struct ColorBurn : IBlendMode
{
    static float3 apply(float3 below, float3 above);
}
```

## Behavior

- A backdrop at or above 1 stays 1 and a source at or below 0 gives 0; the result stops at 0.

## Examples

### Usage

```slang
float4 r = blend<Blend.ColorBurn>(below, above);
float3 b = Blend.ColorBurn.apply(cb, cs);   // B(Cb, Cs) on straight colours
```

## Related

- [blend](blend.md)
- [IBlendMode](i-blend-mode.md)
