# Srgb

> sRGB-encoded (r, g, b), 0..1 for SDR; also the transfer functions `Srgb.encode` and `Srgb.decode`.

Source: https://skathi.land/shaders/srgb/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Srgb : IColorSpace { ... };

float3 c = color.to<Srgb>();       // sRGB-encoded r, g, b
Color back = Color.from<Srgb>(c, alpha);
```

## Behavior

- `Srgb.encode(linear)` and `Srgb.decode(encoded)` are the CSS Color 4 transfer functions, per channel, mirrored below 0 and extended above 1.
- Interpolating here (`mix<Srgb>`) is what CSS `color-mix(in srgb, …)` and a CSS transition do.

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
