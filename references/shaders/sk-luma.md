# sk_luma

> Relative luminance of a linear-ish RGB triple.

Source: https://skathi.land/shaders/sk-luma/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

float sk_luma(float3 rgb);
```

Returns: Rec. 709 luma, `dot(rgb, float3(0.2126, 0.7152, 0.0722))`.

## Behavior

- It weights whatever it is given; on sRGB-encoded values it is not luminance. `Color.luminance()` decodes first.

## Related

- [Color.luminance](color-luminance.md)
