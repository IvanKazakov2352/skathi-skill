# LinearSrgb

> Linear-light sRGB (r, g, b), CSS `srgb-linear`: 1.0 is SDR white.

Source: https://skathi.land/shaders/linear-srgb/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct LinearSrgb : IColorSpace { ... };

float3 c = color.to<LinearSrgb>();       // linear r, g, b
Color back = Color.from<LinearSrgb>(c, alpha);
```

## Behavior

- Mixing here is physically additive light: what a blur or a cross-fade of light does.

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
