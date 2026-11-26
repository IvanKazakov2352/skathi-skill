# sk_clamp_extended

> A premultiplied colour made valid for a half-float frame: alpha clamped to 0..1, rgb to 0..`alpha * headroom`.

Source: https://skathi.land/shaders/sk-clamp-extended/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 sk_clamp_extended(float4 color, float headroom);
```

## Behavior

- The engine applies it to what `shade` returns in an HDR window, with the brightest value under the pixel as `headroom`; call it to keep an intermediate result in the same bounds. A headroom below 1 counts as 1, and the bound never exceeds the largest half float.
