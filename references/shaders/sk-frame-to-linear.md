# sk_frame_to_linear

> A premultiplied, sRGB-encoded sample to premultiplied linear light, 1.0 at SDR white, as the HDR output shows it; `sk_linear_to_frame` is its exact inverse.

Source: https://skathi.land/shaders/sk-frame-to-linear/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

/// A premultiplied, sRGB-encoded frame value -> premultiplied linear light, 1.0 SDR white, extended above it and below 0. The light an HDR output pass shows for it: up to alpha decoded as stored, the part above alpha decoded straight. Exactly inverted by `sk_linear_to_frame`.
float4 sk_frame_to_linear(float4 frame);
/// Premultiplied linear light -> the frame's premultiplied, sRGB-encoded value; the inverse of `sk_frame_to_linear`.
float4 sk_linear_to_frame(float4 light);
```

## Behavior

- Up to alpha a channel is decoded as stored; the part above alpha, HDR light, is decoded straight and added. Negative values decode with their sign.
- Use it for `input.content` or an `SkTexture` in a `[SkBackdropLinear]` effect, or to work in linear light in any effect and encode the result back.

## Related

- [[SkBackdropLinear]](sk-backdrop-linear.md)
- [Color.fromPremultiplied](color-from-premultiplied.md)
