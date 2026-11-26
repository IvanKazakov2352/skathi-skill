# XyzD50

> CIE XYZ relative to D50 by the Bradford transform, CSS `xyz-d50`.

Source: https://skathi.land/shaders/xyz-d50/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct XyzD50 : IColorSpace { ... };

float3 c = color.to<XyzD50>();       // X, Y, Z
Color back = Color.from<XyzD50>(c, alpha);
```

## Behavior

- D50 is the white point CIE Lab and LCH are defined against.

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
