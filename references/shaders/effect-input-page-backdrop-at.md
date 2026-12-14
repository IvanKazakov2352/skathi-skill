# EffectInput.pageBackdropAt

> The page alone at a point: `rawBackdropAt` without the pictures of `<sk-layer>` elements under it.

Source: https://skathi.land/shaders/effect-input-page-backdrop-at/

- Kind: Method (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

// EffectInput
/// The page alone at a window UV: `rawBackdropAt` without the pictures of native layers under it, with the page's own alpha. What the engine writes back outside the element's shape; an effect that draws there on purpose (`[SkBleed]`) composites over this, so the live layer shows through.
float4 pageBackdropAt(float2 uv);
/// The page alone at a point in this element's device pixels.
float4 pageBackdropAtPx(float2 px);
```

Returns: Premultiplied, sRGB-encoded RGBA with the page's own alpha; zero without `[SkBackdrop]`.

## Behavior

- `backdropAt` and `rawBackdropAt` hold the page over the pictures of `<sk-layer>` elements under it, as the viewer sees it; this holds the page alone. Without such pictures the two are equal.
- The engine writes this back outside the element's shape, so the live layer keeps showing through a transparent page there. An effect that draws in its bleed on purpose composites over it.

## Related

- [EffectInput.backdropAt](effect-input-backdrop-at.md)
- [[SkBackdrop]](sk-backdrop.md)
