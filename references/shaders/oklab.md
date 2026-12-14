# Oklab

> OKLab, CSS `oklab()`: (L 0..1, a, b), a and b about -0.4..0.4.

Source: https://skathi.land/shaders/oklab/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

struct Oklab : IColorSpace
{
    static float3 fromLinearSrgb(float3 rgb);
    static float3 toLinearSrgb(float3 c);
    static int hueIndex();
    static bool achromatic(float3 c);
}
```

## Behavior

- The CSS default for `color-mix()` and gradients, and `Color.mix`'s default.
- L above 1 is brighter than SDR white.

## Examples

### Usage

```slang
float3 c = color.to<Oklab>();       // L, a, b
Color back = Color.from<Oklab>(c, alpha);
```

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
