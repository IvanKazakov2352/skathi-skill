# sk_luma

> Rec. 709 luma of an RGB triple: `dot(rgb, (0.2126, 0.7152, 0.0722))`.

Source: https://skathi.land/shaders/sk-luma/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float sk_luma(float3 rgb);
```

## Behavior

- It weights whatever it is given; on sRGB-encoded values it is not luminance. `Color.luminance()` decodes first.

## Related

- [Color.luminance](color-luminance.md)
