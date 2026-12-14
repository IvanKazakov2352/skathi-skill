# Color.toSrgb

> Straight-alpha sRGB-encoded RGBA: return it from a `straightAlpha` effect.

Source: https://skathi.land/shaders/color-to-srgb/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
float4 toSrgb();
```

## Related

- [Color.fromSrgb](color-from-srgb.md)
- [IEffect](i-effect.md)
