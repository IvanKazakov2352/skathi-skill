# EffectInput.pageBackdropAt

> The page alone at a point: `rawBackdropAt` without the pictures of `<sk-layer>` elements under it.

Source: https://skathi.land/shaders/effect-input-page-backdrop-at/

- Kind: Method (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 pageBackdropAt(float2 uv);
float4 pageBackdropAtPx(float2 px);
```

Returns: Premultiplied, sRGB-encoded RGBA with the page's own alpha; zero without `[SkBackdrop]`.

## Behavior

- `backdropAt` and `rawBackdropAt` hold the page over the pictures of `<sk-layer>` elements under it, as the viewer sees it; this holds the page alone. Without such pictures the two are equal.
- The engine writes this back outside the element's shape, so the live layer keeps showing through a transparent page there. An effect that draws in its bleed on purpose composites over it.

## Related

- [EffectInput.backdropAt](effect-input-backdrop-at.md)
- [[SkBackdrop]](sk-backdrop.md)
