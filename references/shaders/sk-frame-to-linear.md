# sk_frame_to_linear

> A premultiplied, sRGB-encoded sample to premultiplied linear light, 1.0 at SDR white, as the HDR output shows it; `sk_linear_to_frame` is its exact inverse.

Source: https://skathi.land/shaders/sk-frame-to-linear/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 sk_frame_to_linear(float4 frame);
float4 sk_linear_to_frame(float4 light);
```

## Behavior

- Up to alpha a channel is decoded as stored; the part above alpha, HDR light, is decoded straight and added. Negative values decode with their sign.
- Use it for `input.content` or an `SkTexture` in a `[SkBackdropLinear]` effect, or to work in linear light in any effect and encode the result back.

## Related

- [[SkBackdropLinear]](sk-backdrop-linear.md)
- [Color.fromPremultiplied](color-from-premultiplied.md)
