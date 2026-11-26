# Blend.HardLight

> CSS `mix-blend-mode: hard-light`: multiply where Cs ≤ 0.5, screen above.

Source: https://skathi.land/shaders/blend-hard-light/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 r = blend<Blend.HardLight>(below, above);
float3 b = Blend.HardLight.apply(cb, cs);   // B(Cb, Cs) on straight colours
```

## Related

- [blend](blend.md)
- [IBlendMode](i-blend-mode.md)
