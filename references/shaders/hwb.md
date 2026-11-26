# Hwb

> CSS `hwb()` over sRGB-encoded values: (hue°, whiteness 0..1, blackness 0..1).

Source: https://skathi.land/shaders/hwb/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Hwb : IColorSpace { ... };

float3 c = color.to<Hwb>();       // h°, w, b
Color back = Color.from<Hwb>(c, alpha);
```

## Behavior

- Whiteness plus blackness of 1 or more is a grey of `w / (w + b)`, as in CSS.

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
