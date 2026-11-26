# Oklch

> OKLCH, CSS `oklch()`: (L 0..1, chroma 0..~0.37, hue°).

Source: https://skathi.land/shaders/oklch/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct Oklch : IColorSpace { ... };

float3 c = color.to<Oklch>();       // L, C, h°
Color back = Color.from<Oklch>(c, alpha);
```

## Behavior

- The space for changing one perceptual property at a time: lightness without a hue shift, a hue turn at even lightness.
- A chroma of 0.0001 or less is a grey, with hue 0. CSS uses 0.000004; the larger threshold is float precision, and is far below what an eye sees.

## Examples

### Work in Oklch

```slang
float3 lch = c.to<Oklch>();
lch.z += input.time * 30.0;   // turn the hue, keep lightness and chroma
return Color.from<Oklch>(lch, c.alpha).toPremultiplied();
```

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
