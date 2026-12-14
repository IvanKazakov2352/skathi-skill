# EffectInput.historyAt

> The effect's state as the last step stored it, with `[SkHistory]`.

Source: https://skathi.land/shaders/effect-input-history-at/

- Kind: Method (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

// EffectInput
/// The state at a window UV (`input.uv` space).
float4 historyAt(float2 uv);
/// The state at a point in this element's device pixels (`input.px`).
float4 historyAtPx(float2 px);
/// The size of the history in texels: the drawn quad's, in device pixels.
float2 historySize();
```

Returns: What `update` (or `shade`) returned, raw: not premultiplied, not clamped, 16-bit float.

## Behavior

- One texel per device pixel of the drawn quad, clamped at its edge. Zero on the first frame.

## Related

- [[SkHistory]](sk-history.md)
