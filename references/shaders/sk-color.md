# [SkColor]

> The CSS argument is a `<color>`: a `float4` of straight-alpha, sRGB-encoded RGBA in 0..1.

Source: https://skathi.land/shaders/sk-color/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkColor]
```

## Behavior

- Only legal on a `float4`.
- `lab()`, `oklch()`, `color()` and the rest are converted to sRGB and clipped to 0..1 per channel, as a browser paints them on an sRGB display; `color-mix()` and relative colours arrive computed.
- A transition between two values interpolates the four channels as they are, in sRGB-encoded straight alpha.
- Read it with `Color.fromSrgb(tint)` from `sk.color`; `sk_premultiply(tint)` gives what `shade` returns.

## Examples

### Usage

```slang
[SkColor] [SkDefault("#7fd4ff")] float4 tint;
```

## Related

- [Color.fromSrgb](color-from-srgb.md)
- [sk_premultiply](sk-premultiply.md)
- [SkColors](sk-colors.md)
