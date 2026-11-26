# XyzD65

> CIE XYZ relative to D65, CSS `xyz-d65`: Y 1.0 is SDR white.

Source: https://skathi.land/shaders/xyz-d65/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct XyzD65 : IColorSpace { ... };

float3 c = color.to<XyzD65>();       // X, Y, Z
Color back = Color.from<XyzD65>(c, alpha);
```

## Behavior

- The hub of the CSS conversions; values above 1 are kept.

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
