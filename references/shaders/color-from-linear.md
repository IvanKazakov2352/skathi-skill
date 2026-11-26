# Color.fromLinear

> From straight-alpha, linear-light sRGB: values you computed in light, or a `[SkLinear]` texture that holds light.

Source: https://skathi.land/shaders/color-from-linear/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
static Color fromLinear(float4 rgba);
static Color fromLinear(float3 rgb);   // opaque
```

## Related

- [Color.toLinear](color-to-linear.md)
