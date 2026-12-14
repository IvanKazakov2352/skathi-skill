# Lab

> CIE Lab, CSS `lab()`, D50: (L 0..100, a, b), a and b about -125..125.

Source: https://skathi.land/shaders/lab/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

struct Lab : IColorSpace
{
    static float3 fromLinearSrgb(float3 rgb);
    static float3 toLinearSrgb(float3 c);
    static int hueIndex();
    static bool achromatic(float3 c);
}
```

## Behavior

- L above 100 is brighter than SDR white.

## Examples

### Usage

```slang
float3 c = color.to<Lab>();       // L, a, b
Color back = Color.from<Lab>(c, alpha);
```

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
