# SkTexture

> An image parameter, `url(...)` in CSS. At most four per effect.

Source: https://skathi.land/shaders/sk-texture/

- Kind: Struct (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct SkTexture
{
    float2 size;                    // texels; (0, 0) while missing
    bool loaded();
    float4 sample(float2 uv);       // clamped to the edge
    float4 sampleRepeat(float2 uv); // repeating
};
```

## Behavior

- Resolved like an `<img src>`. Until it has loaded, or when it fails or is omitted, every read returns the field's `[SkDefault]` colour, transparent without one.
- A colour image samples premultiplied and sRGB-encoded; `[SkLinear]` samples it as stored.
- Sampled bilinearly at mip 0, so safe in loops and branches.

## Related

- [[SkLinear]](sk-linear.md)
- [[SkDefault]](sk-default.md)
