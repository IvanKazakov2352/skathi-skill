# Color.fromLinear

> Build a colour from straight-alpha, linear-light sRGB, such as values computed in light or sampled from a `[SkLinear]` texture.

Source: https://skathi.land/shaders/color-from-linear/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
/// From straight-alpha linear-light sRGB.
static Color fromLinear(float4 rgba);
/// From linear-light sRGB, opaque.
static Color fromLinear(float3 rgb);
```

## Related

- [Color.toLinear](color-to-linear.md)
