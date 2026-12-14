# Lch

> CIE LCH, CSS `lch()`: (L 0..100, chroma 0..~150, hue°).

Source: https://skathi.land/shaders/lch/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

struct Lch : IColorSpace
{
    static float3 fromLinearSrgb(float3 rgb);
    static float3 toLinearSrgb(float3 c);
    static int hueIndex();
    static bool achromatic(float3 c);
}
```

## Behavior

- A chroma of 0.0015 or less is a grey, whose hue is powerless (CSS's threshold); `to<Lch>()` gives it hue 0.

## Examples

### Usage

```slang
float3 c = color.to<Lch>();       // L, C, h°
Color back = Color.from<Lch>(c, alpha);
```

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
