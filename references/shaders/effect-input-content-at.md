# EffectInput.contentAt

> The element's own painting at another point, with `[SkContent]`.

Source: https://skathi.land/shaders/effect-input-content-at/

- Kind: Method (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 contentAt(float2 uv);
float4 contentAtPx(float2 px);
float2 contentSize();
```

Returns: Premultiplied, sRGB-encoded RGBA, transparent where the element painted nothing; zero without `[SkContent]`.

## Behavior

- The content covers the whole window; `contentSize()` is its size in texels, one per device pixel.

## Related

- [[SkContent]](sk-content.md)
