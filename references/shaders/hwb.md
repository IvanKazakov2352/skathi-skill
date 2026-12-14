# Hwb

> CSS `hwb()` over sRGB-encoded values: (hue°, whiteness 0..1, blackness 0..1).

Source: https://skathi.land/shaders/hwb/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

struct Hwb : IColorSpace
{
    static float3 fromLinearSrgb(float3 rgb);
    static float3 toLinearSrgb(float3 c);
    static int hueIndex();
    static bool achromatic(float3 c);
}
```

## Behavior

- Whiteness plus blackness of 1 or more is a grey of `w / (w + b)`, as in CSS.

## Examples

### Usage

```slang
float3 c = color.to<Hwb>();       // h°, w, b
Color back = Color.from<Hwb>(c, alpha);
```

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
