# sk_clamp_extended

> `sk_clamp_premultiplied` for a half-float frame, where rgb above alpha is light above SDR white that the HDR output pass shows as such: rgb is cut at `alpha * headroom` (sRGB-encoded) instead, and at the largest half float.

Source: https://skathi.land/shaders/sk-clamp-extended/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

float4 sk_clamp_extended(float4 color, float headroom);
```

## Behavior

- The engine applies it to what `shade` returns in an HDR window, with the brightest value under the pixel as `headroom`; call it to keep an intermediate result in the same bounds. A headroom below 1 counts as 1, and the bound never exceeds the largest half float.
