# Oklab

> OKLab, CSS `oklab()`: (L 0..1, a, b), a and b about -0.4..0.4.

Source: https://skathi.land/shaders/oklab/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Oklab : IColorSpace { ... };

float3 c = color.to<Oklab>();       // L, a, b
Color back = Color.from<Oklab>(c, alpha);
```

## Behavior

- The CSS default for `color-mix()` and gradients, and `Color.mix`'s default.
- L above 1 is brighter than SDR white.

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
