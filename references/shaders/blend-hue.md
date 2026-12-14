# Blend.Hue

> CSS `mix-blend-mode: hue`: the source's hue with the backdrop's saturation and luminosity.

Source: https://skathi.land/shaders/blend-hue/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Blend
struct Hue : IBlendMode
{
    static float3 apply(float3 below, float3 above);
}
```

## Behavior

- Works on whole colours through the spec's `Lum`, `Sat` and `ClipColor` (luminosity 0.3 R + 0.59 G + 0.11 B), and ClipColor brings the result into 0..1, so this mode does not carry HDR values.

## Examples

### Usage

```slang
float4 r = blend<Blend.Hue>(below, above);
float3 b = Blend.Hue.apply(cb, cs);   // B(Cb, Cs) on straight colours
```

## Related

- [blend](blend.md)
- [IBlendMode](i-blend-mode.md)
