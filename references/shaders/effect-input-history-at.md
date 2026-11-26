# EffectInput.historyAt

> The effect's state as the last step stored it, with `[SkHistory]`.

Source: https://skathi.land/shaders/effect-input-history-at/

- Kind: Method (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 historyAt(float2 uv);
float4 historyAtPx(float2 px);
float2 historySize();
```

Returns: What `update` (or `shade`) returned, raw: not premultiplied, not clamped, 16-bit float.

## Behavior

- One texel per device pixel of the drawn quad, clamped at its edge. Zero on the first frame.

## Related

- [[SkHistory]](sk-history.md)
