# Hsl

> CSS `hsl()` over sRGB-encoded values: (hue°, saturation 0..1, lightness 0..1).

Source: https://skathi.land/shaders/hsl/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

struct Hsl : IColorSpace
{
    static float3 fromLinearSrgb(float3 rgb);
    static float3 toLinearSrgb(float3 c);
    static int hueIndex();
    static bool achromatic(float3 c);
}
```

## Behavior

- Saturation and lightness are fractions, not percentages: `hsl(150 77.78% 55%)` is `float3(150.0, 0.7778, 0.55)`.
- A negative saturation from an out-of-gamut colour is made positive by turning the hue 180°, as CSS Color 4 does. A grey (saturation ≤ 0.001) has hue 0.

## Examples

### Usage

```slang
float3 c = color.to<Hsl>();       // h°, s, l
Color back = Color.from<Hsl>(c, alpha);
```

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
