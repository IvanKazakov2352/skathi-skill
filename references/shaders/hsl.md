# Hsl

> CSS `hsl()` over sRGB-encoded values: (hue°, saturation 0..1, lightness 0..1).

Source: https://skathi.land/shaders/hsl/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Hsl : IColorSpace { ... };

float3 c = color.to<Hsl>();       // h°, s, l
Color back = Color.from<Hsl>(c, alpha);
```

## Behavior

- Saturation and lightness are fractions, not percentages: `hsl(150 77.78% 55%)` is `float3(150.0, 0.7778, 0.55)`.
- A negative saturation from an out-of-gamut colour is made positive by turning the hue 180°, as CSS Color 4 does. A grey (saturation ≤ 0.001) has hue 0.

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
