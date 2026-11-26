# Blend.Saturation

> CSS `mix-blend-mode: saturation`: the source's saturation with the backdrop's hue and luminosity.

Source: https://skathi.land/shaders/blend-saturation/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 r = blend<Blend.Saturation>(below, above);
float3 b = Blend.Saturation.apply(cb, cs);   // B(Cb, Cs) on straight colours
```

## Behavior

- Works on whole colours through the spec's `Lum`, `Sat` and `ClipColor` (luminosity 0.3 R + 0.59 G + 0.11 B), and ClipColor brings the result into 0..1, so this mode does not carry HDR values.

## Related

- [blend](blend.md)
- [IBlendMode](i-blend-mode.md)
