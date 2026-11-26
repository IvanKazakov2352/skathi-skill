# EffectInput

> Everything the engine hands `shade` about this pixel: coordinates, coverage, time and the samples the effect asked for.

Source: https://skathi.land/shaders/effect-input/

- Kind: Struct (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
struct EffectInput
{
    float2 uv;          // window UV, 0..1 across the window
    float2 local;       // 0..1 across the element; outside it in the bleed
    float2 px;          // device pixels from the element's top-left
    float2 size;        // the element's size in device pixels
    float4 backdrop;    // backdropAt(uv): premultiplied, sRGB-encoded (linear with [SkBackdropLinear])
    float sd;           // signed distance to the element's rounded rect, device px
    float coverage;     // antialiased coverage of that rect
    float time;         // seconds, performance.now() / 1000
    float scale;        // device pixels per CSS pixel
    float bleed;        // the [SkBleed] value in device pixels
    float opacity;      // the element's opacity, applied by the engine
    float clip;         // coverage of a rounded overflow clip, applied by the engine
    bool hasBackdrop;
    bool backdropLinear; // [SkBackdropLinear]: backdrop reads are linear light
    float4 content;    // contentAt(uv), with [SkContent]
    bool hasContent;
    float4 history;     // historyAtPx(px), with [SkHistory]
    bool hasHistory;
    bool historyPass;   // true while update() runs
    uint quad;
};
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
