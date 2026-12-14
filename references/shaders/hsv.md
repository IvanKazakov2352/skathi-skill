# Hsv

> HSV (HSB) over sRGB-encoded values: (hue°, saturation 0..1, value 0..1).

Source: https://skathi.land/shaders/hsv/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

struct Hsv : IColorSpace
{
    static float3 fromLinearSrgb(float3 rgb);
    static float3 toLinearSrgb(float3 c);
    static int hueIndex();
    static bool achromatic(float3 c);
}
```

## Behavior

- Not a CSS space, but what colour pickers show. A grey has hue 0.

## Examples

### Usage

```slang
float3 c = color.to<Hsv>();       // h°, s, v
Color back = Color.from<Hsv>(c, alpha);
```

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
