# Lab

> CIE Lab, CSS `lab()`, D50: (L 0..100, a, b), a and b about -125..125.

Source: https://skathi.land/shaders/lab/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Lab : IColorSpace { ... };

float3 c = color.to<Lab>();       // L, a, b
Color back = Color.from<Lab>(c, alpha);
```

## Behavior

- L above 100 is brighter than SDR white.

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
