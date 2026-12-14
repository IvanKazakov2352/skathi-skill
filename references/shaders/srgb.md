# Srgb

> sRGB-encoded (r, g, b), 0..1 for SDR; also the transfer functions `Srgb.encode` and `Srgb.decode`.

Source: https://skathi.land/shaders/srgb/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

struct Srgb : IColorSpace
{
    /// Linear light -> sRGB-encoded, per channel, extended (sign-preserving).
    static float3 encode(float3 linear);
    /// sRGB-encoded -> linear light, per channel, extended (sign-preserving).
    static float3 decode(float3 encoded);
    static float3 fromLinearSrgb(float3 rgb);
    static float3 toLinearSrgb(float3 c);
    static int hueIndex();
    static bool achromatic(float3 c);
}
```

## Behavior

- `Srgb.encode(linear)` and `Srgb.decode(encoded)` are the CSS Color 4 transfer functions, per channel, mirrored below 0 and extended above 1.
- Interpolating here (`mix<Srgb>`) is what CSS `color-mix(in srgb, …)` and a CSS transition do.

## Examples

### Usage

```slang
float3 c = color.to<Srgb>();       // sRGB-encoded r, g, b
Color back = Color.from<Srgb>(c, alpha);
```

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
