# Color.fromSrgb

> From straight-alpha sRGB-encoded RGBA: an `[SkColor]` field, a colour written in the shader, or what a `straightAlpha` effect returns.

Source: https://skathi.land/shaders/color-from-srgb/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
/// From straight-alpha sRGB-encoded RGBA: an `[SkColor]` field, a colour written in the shader, or what a `straightAlpha` effect returns.
static Color fromSrgb(float4 rgba);
/// From sRGB-encoded rgb, opaque.
static Color fromSrgb(float3 rgb);
```

## Behavior

- This is the encoding of an `[SkColor]` parameter, of a `#hex` or `rgb()` written as numbers, and of what a `straightAlpha` effect returns.
- Channels outside 0..1 are decoded with the sRGB curve mirrored below 0 and extended above 1, as scRGB does.

## Related

- [[SkColor]](sk-color.md)
- [Color.toSrgb](color-to-srgb.md)
- [Color.fromPremultiplied](color-from-premultiplied.md)
