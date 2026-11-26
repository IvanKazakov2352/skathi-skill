# Color.from

> From coordinates in a colour space: `Color.from<Oklch>(float3(0.7, 0.12, 200.0))`.

Source: https://skathi.land/shaders/color-from/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
static Color from<S : IColorSpace>(float3 coords, float alpha = 1.0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `S` | `IColorSpace` | The space: `Srgb`, `LinearSrgb`, `Hsl`, `Hsv`, `Hwb`, `XyzD65`, `XyzD50`, `Lab`, `Lch`, `Oklab` or `Oklch`. |
| `coords` | `float3` | Coordinates in the space's own units; hues in degrees. |
| `alpha` (optional) | `float` | Straight alpha. Default: `1.0`. |

## Related

- [Color.to](color-to.md)
- [IColorSpace](i-color-space.md)
