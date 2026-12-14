# XyzD65

> CIE XYZ relative to D65, CSS `xyz-d65`: Y 1.0 is SDR white.

Source: https://skathi.land/shaders/xyz-d65/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

struct XyzD65 : IColorSpace
{
    static float3 fromLinearSrgb(float3 rgb);
    static float3 toLinearSrgb(float3 c);
    static int hueIndex();
    static bool achromatic(float3 c);
}
```

## Behavior

- The hub of the CSS conversions; values above 1 are kept.

## Examples

### Usage

```slang
float3 c = color.to<XyzD65>();       // X, Y, Z
Color back = Color.from<XyzD65>(c, alpha);
```

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
