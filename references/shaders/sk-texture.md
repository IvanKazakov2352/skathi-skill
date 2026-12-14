# SkTexture

> An image parameter, `url(...)` in CSS. At most four per effect.

Source: https://skathi.land/shaders/sk-texture/

- Kind: Struct (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

struct SkTexture
{
    /// The image's size in texels; (0, 0) while it is missing.
    float2 size;
    bool loaded();
    /// The image at a 0..1 UV, clamped to its edge texels outside it.
    float4 sample(float2 uv);
    /// The image at a UV, repeating outside 0..1.
    float4 sampleRepeat(float2 uv);
}
```

## Behavior

- Resolved like an `<img src>`. Until it has loaded, or when it fails or is omitted, every read returns the field's `[SkDefault]` colour, transparent without one.
- A colour image samples premultiplied and sRGB-encoded; `[SkLinear]` samples it as stored.
- Sampled bilinearly at mip 0, so safe in loops and branches.

## Related

- [[SkLinear]](sk-linear.md)
- [[SkDefault]](sk-default.md)
