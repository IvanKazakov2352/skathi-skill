# IColorSpace

> A colour space a `Color` converts to and from. Coordinates are float3 in the space's own units (see each space); hue is in degrees, 0..360.

Source: https://skathi.land/shaders/i-color-space/

- Kind: Interface (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

interface IColorSpace
{
    /// Coordinates in this space from linear sRGB (D65).
    static float3 fromLinearSrgb(float3 rgb);
    /// Linear sRGB (D65) from coordinates in this space.
    static float3 toLinearSrgb(float3 c);
    /// Which coordinate is the hue: 0 (h, s, l), 2 (L, C, h), or -1 for none.
    static int hueIndex();
    /// Whether the hue of `c` is powerless (CSS Color 4): a grey has none.
    static bool achromatic(float3 c);
}
```

## Behavior

- Every space converts through linear sRGB. Generic code over `S : IColorSpace` is specialised by the compiler: there is no dynamic dispatch, and only the spaces used are compiled in.
- A space of your own is a struct that implements the four functions.

## Related

- [convert](convert.md)
- [Color.from](color-from.md)
- [Color.to](color-to.md)
- [Color.mix](color-mix.md)
