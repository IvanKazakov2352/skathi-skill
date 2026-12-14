# XyzD50

> CIE XYZ relative to D50 by the Bradford transform, CSS `xyz-d50`.

Source: https://skathi.land/shaders/xyz-d50/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

struct XyzD50 : IColorSpace
{
    static float3 fromLinearSrgb(float3 rgb);
    static float3 toLinearSrgb(float3 c);
    static int hueIndex();
    static bool achromatic(float3 c);
}
```

## Behavior

- D50 is the white point CIE Lab and LCH are defined against.

## Examples

### Usage

```slang
float3 c = color.to<XyzD50>();       // X, Y, Z
Color back = Color.from<XyzD50>(c, alpha);
```

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
