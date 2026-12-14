# Color.fromPremultiplied

> From premultiplied sRGB-encoded RGBA, what the engine samples: `input.backdrop`, `backdropAt`, `content`, `contentAt`, an `SkTexture`. Fully transparent reads as transparent black.

Source: https://skathi.land/shaders/color-from-premultiplied/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
static Color fromPremultiplied(float4 rgba);
```

## Behavior

- Use it for `input.backdrop`, `backdropAt`, `rawBackdropAt`, `input.content`, `contentAt` and an `SkTexture` without `[SkLinear]`.
- The engine premultiplies in sRGB-encoded space, so this divides by alpha before decoding. A fully transparent sample reads as transparent black.
- In an HDR window a sample can exceed 1.0; the value is kept.

## Related

- [EffectInput.backdropAt](effect-input-backdrop-at.md)
- [Color.toPremultiplied](color-to-premultiplied.md)
