# Hsv

> HSV (HSB) over sRGB-encoded values: (hue°, saturation 0..1, value 0..1).

Source: https://skathi.land/shaders/hsv/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Hsv : IColorSpace { ... };

float3 c = color.to<Hsv>();       // h°, s, v
Color back = Color.from<Hsv>(c, alpha);
```

## Behavior

- Not a CSS space, but what colour pickers show. A grey has hue 0.

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
