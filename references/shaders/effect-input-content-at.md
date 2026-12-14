# EffectInput.contentAt

> The element's own painting at another point, with `[SkContent]`.

Source: https://skathi.land/shaders/effect-input-content-at/

- Kind: Method (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

// EffectInput
/// The element's painting at a window UV (`input.uv` space).
float4 contentAt(float2 uv);
/// The element's painting at a point in its device pixels (`input.px`).
float4 contentAtPx(float2 px);
/// The size of the content texture in texels: the window's, in device pixels. One texel is one `px` unit.
float2 contentSize();
```

Returns: Premultiplied, sRGB-encoded RGBA, transparent where the element painted nothing; zero without `[SkContent]`.

## Behavior

- The content covers the whole window; `contentSize()` is its size in texels, one per device pixel.

## Related

- [[SkContent]](sk-content.md)
