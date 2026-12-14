# LinearSrgb

> Linear-light sRGB (r, g, b), CSS `srgb-linear`: 1.0 is SDR white.

Source: https://skathi.land/shaders/linear-srgb/

- Kind: Struct (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

struct LinearSrgb : IColorSpace
{
    static float3 fromLinearSrgb(float3 rgb);
    static float3 toLinearSrgb(float3 c);
    static int hueIndex();
    static bool achromatic(float3 c);
}
```

## Behavior

- Mixing here is physically additive light: what a blur or a cross-fade of light does.

## Examples

### Usage

```slang
float3 c = color.to<LinearSrgb>();       // linear r, g, b
Color back = Color.from<LinearSrgb>(c, alpha);
```

## Related

- [IColorSpace](i-color-space.md)
- [Color.to](color-to.md)
- [Color.from](color-from.md)
