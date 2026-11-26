# Blend.SoftLight

> CSS `mix-blend-mode: soft-light`: the W3C soft-light, a gentler hard-light.

Source: https://skathi.land/shaders/blend-soft-light/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 r = blend<Blend.SoftLight>(below, above);
float3 b = Blend.SoftLight.apply(cb, cs);   // B(Cb, Cs) on straight colours
```

## Behavior

- A backdrop below 0 reads as 0 under the formula's square root.

## Related

- [blend](blend.md)
- [IBlendMode](i-blend-mode.md)
