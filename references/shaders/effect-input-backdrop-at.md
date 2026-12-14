# EffectInput.backdropAt

> The backdrop at another point: blurred to `[SkBackdropRadius]`, or the untouched snapshot with `rawBackdropAt`.

Source: https://skathi.land/shaders/effect-input-backdrop-at/

- Kind: Method (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

// EffectInput
/// The backdrop at a window UV (`input.uv` space), blurred to `[SkBackdropRadius]` when the effect declares one.
float4 backdropAt(float2 uv);
/// The backdrop at a point in this element's device pixels (`input.px` space), blurred like `backdropAt`.
float4 backdropAtPx(float2 px);
/// The untouched backdrop at a window UV, never blurred.
float4 rawBackdropAt(float2 uv);
/// The untouched backdrop at a point in this element's device pixels.
float4 rawBackdropAtPx(float2 px);
```

Returns: Premultiplied, sRGB-encoded RGBA (premultiplied linear light with `[SkBackdropLinear]`); zero without `[SkBackdrop]`.

## Behavior

- The backdrop covers the whole window as it was before this effect; outside the window it clamps to the edge. With `[SkBackdropReach]` a read clamps to the drawn quad grown by the reach.
- It holds neither the element's own background nor another backdrop effect of the same group.
- Sampled at mip 0, so safe in loops and branches.

## Related

- [[SkBackdrop]](sk-backdrop.md)
- [Color.fromPremultiplied](color-from-premultiplied.md)
