# EffectInput

> Everything the engine hands `shade` about this pixel: coordinates, coverage, time and the samples the effect requested.

Source: https://skathi.land/shaders/effect-input/

- Kind: Struct (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

struct EffectInput
{
    /// Screen-space UV of this pixel (0..1 across the whole window). This is the coordinate `backdrop` was sampled at.
    float2 uv;
    /// Position within the element box, normalised 0..1. Values outside 0..1 occur when the effect declares a `[SkBleed]` parameter.
    float2 local;
    /// Position within the element box in DEVICE pixels (top-left origin).
    float2 px;
    /// Element box size in device pixels.
    float2 size;
    /// The backdrop behind this pixel, premultiplied: `backdropAt(uv)`. All zero for effects that did not ask for it. sRGB-encoded, or linear light with `[SkBackdropLinear]`.
    float4 backdrop;
    /// Signed distance to the ELEMENT's rounded rect in device pixels: negative inside, 0 on the edge, positive outside.
    float sd;
    /// Antialiased coverage of the element's rounded rect. 1 well inside, 0 well outside.
    float coverage;
    /// Seconds on the effect clock, which shares its zero with JS: `input.time == performance.now() / 1000` (rAF timestamps too).
    float time;
    /// Device pixels per logical pixel (the DPI scale factor).
    float scale;
    /// How far outside the element's border box the drawn quad reaches, in device pixels (the resolved `[SkBleed]` parameter, 0 without one).
    float bleed;
    /// The element's `opacity`, already folded into the coverage the engine applies after `shade` — exposed because an effect may want to fade a component of its own by the same amount.
    float opacity;
    /// The coverage of the content mask, the rounded clip of an `overflow` ancestor with a `border-radius`: 1 inside it, and everywhere for a square one. Folded into the coverage the engine applies after `shade`, like `opacity`.
    float clip;
    /// Whether this effect asked for the backdrop.
    bool hasBackdrop;
    /// The element's own painting at this pixel, premultiplied: `contentAt(uv)`. All zero without `[SkContent]`.
    float4 content;
    /// Whether this effect reads its content (`[SkContent]`).
    bool hasContent;
    /// This effect's state at this pixel as the last step stored it: `historyAtPx(px)`. All zero without `[SkHistory]`, on the first frame, and where the engine keeps no history (see `[SkHistory]`).
    float4 history;
    /// Whether this quad has a history to read.
    bool hasHistory;
    /// Whether this run computes the next history state (`update`) rather than the element's pixels.
    bool historyPass;
    /// This quad's index in the instance buffer.
    uint quad;
    /// `[SkBackdropLinear]`: every backdrop read is linear light.
    bool backdropLinear;
    float param(uint slot);
    float4 backdropAt(float2 uv);
    float4 backdropAtPx(float2 px);
    float4 rawBackdropAt(float2 uv);
    float4 rawBackdropAtPx(float2 px);
    float4 pageBackdropAt(float2 uv);
    float4 pageBackdropAtPx(float2 px);
    float2 pxToUv(float2 px);
    float4 contentAt(float2 uv);
    float4 contentAtPx(float2 px);
    float2 contentSize();
    float4 historyAtPx(float2 px);
    float4 historyAt(float2 uv);
    float2 historySize();
    float aa(float distance);
    float2 centered();
}
```

## Behavior

- `backdrop`, `content` and `history` are zero for an effect that did not ask for them.
- Samples of the backdrop, the content and colour images are premultiplied and sRGB-encoded. In an HDR window their channels can exceed 1.0 (and go below 0); `Color.fromPremultiplied` keeps those values.
- `coverage`, `opacity` and `clip` are applied by the engine after `shade`; they are exposed for an effect that wants to fade a part of its own by the same amount.

## Related

- [EffectInput.backdropAt](effect-input-backdrop-at.md)
- [EffectInput.contentAt](effect-input-content-at.md)
- [EffectInput.historyAt](effect-input-history-at.md)
- [EffectInput.centered](effect-input-centered.md)
