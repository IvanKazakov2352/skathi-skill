# Blend.Color

> CSS `mix-blend-mode: color`: the source's hue and saturation with the backdrop's luminosity.

Source: https://skathi.land/shaders/blend-color/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

// Blend
struct Color : IBlendMode
{
    static float3 apply(float3 below, float3 above);
}
```

## Behavior

- Works on whole colours through the spec's `Lum`, `Sat` and `ClipColor` (luminosity 0.3 R + 0.59 G + 0.11 B), and ClipColor brings the result into 0..1, so this mode does not carry HDR values.
- Inside `Blend` it is spelled `Blend.Color`, so it never meets `sk.color`'s `Color`.

## Examples

### Usage

```slang
float4 r = blend<Blend.Color>(below, above);
float3 b = Blend.Color.apply(cb, cs);   // B(Cb, Cs) on straight colours
```

## Related

- [blend](blend.md)
- [IBlendMode](i-blend-mode.md)
