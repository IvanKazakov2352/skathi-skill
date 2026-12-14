# Color.to

> This colour's coordinates in a colour space: `c.to<Oklch>()`.

Source: https://skathi.land/shaders/color-to/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
float3 to<S : IColorSpace>();
```

## Behavior

- Alpha is not part of the coordinates; read `c.alpha`.

## Related

- [Color.from](color-from.md)
- [IColorSpace](i-color-space.md)
