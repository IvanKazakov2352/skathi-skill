# Color.fromSrgb

> From straight-alpha, sRGB-encoded RGBA: an `[SkColor]` field, a colour written in the shader.

Source: https://skathi.land/shaders/color-from-srgb/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
static Color fromSrgb(float4 rgba);
static Color fromSrgb(float3 rgb);   // opaque
```

## Behavior

- This is the encoding of an `[SkColor]` parameter, of a `#hex` or `rgb()` written as numbers, and of what a `straightAlpha` effect returns.
- Channels outside 0..1 are decoded with the sRGB curve mirrored below 0 and extended above 1, as scRGB does.

## Related

- [[SkColor]](sk-color.md)
- [Color.toSrgb](color-to-srgb.md)
- [Color.fromPremultiplied](color-from-premultiplied.md)
