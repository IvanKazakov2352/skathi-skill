# Blend.ColorDodge

> CSS `mix-blend-mode: color-dodge`: B = min(1, Cb / (1 − Cs)); 0 where Cb is 0, 1 where Cs is 1.

Source: https://skathi.land/shaders/blend-color-dodge/

- Kind: Struct (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 r = blend<Blend.ColorDodge>(below, above);
float3 b = Blend.ColorDodge.apply(cb, cs);   // B(Cb, Cs) on straight colours
```

## Behavior

- A backdrop at or below 0 stays 0 and a source at or above 1 gives 1, so no division by zero reaches the result; the result stops at 1, also for an HDR backdrop.

## Related

- [blend](blend.md)
- [IBlendMode](i-blend-mode.md)
