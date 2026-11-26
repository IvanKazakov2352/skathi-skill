# Lch

> CIE LCH, CSS `lch()`: (L 0..100, chroma 0..~150, hue°).

Source: https://skathi.land/shaders/lch/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Lch : IColorSpace { ... };

float3 c = color.to<Lch>();       // L, C, h°
Color back = Color.from<Lch>(c, alpha);
```

## Behavior

- A chroma of 0.0015 or less is a grey, whose hue is powerless (CSS's threshold); `to<Lch>()` gives it hue 0.

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
