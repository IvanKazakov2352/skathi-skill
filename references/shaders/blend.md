# blend

> CSS `mix-blend-mode: M` of premultiplied `above` over premultiplied `below`: blend, then source-over. Premultiplied out, in the encoding the inputs share.

Source: https://skathi.land/shaders/blend/

- Kind: Function (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

/// CSS `mix-blend-mode: M` of premultiplied `above` over premultiplied `below`: blend, then source-over. Premultiplied out, in the encoding the inputs share.
float4 blend<M : IBlendMode>(float4 below, float4 above);
/// `blend<M>` with `opacity` (0..1) applied to `above` first, like CSS `opacity` on the blended layer.
float4 blend<M : IBlendMode>(float4 below, float4 above, float opacity);
/// `blend<M>` on `Color`s, in sRGB-encoded values as CSS blends.
Color blend<M : IBlendMode>(Color below, Color above);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `M` | `IBlendMode` | The mode: `Blend.Multiply`, `Blend.Overlay`, … (see the list). |
| `below` | `float4` | The backdrop, premultiplied. |
| `above` | `float4` | The source, premultiplied. |
| `opacity` (optional) | `float` | Scales `above` first, as CSS `opacity` on the blended layer. |

Returns: The W3C Compositing and Blending formula: `cs·(1 − αb) + cb·(1 − αs) + αs·αb·B(Cb, Cs)`, alpha `αs + αb·(1 − αs)`.

## Behavior

- The engine's colours are sRGB-encoded and premultiplied, and CSS blends sRGB-encoded values, so passing `input.backdrop`, `input.content` or `sk_premultiply(tint)` straight in gives what a browser shows.
- A fully transparent input blends as transparent black, so `blend<M>(below, 0)` is `below`.
- The `Color` form blends sRGB-encoded too; `blendLinear` blends linear light instead.
- The mode is a type, so the call specialises at compile time: only that mode's formula reaches the shader.

## Examples

### A CSS-accurate overlay tint over the backdrop

```slang
import sk;
import sk.blend;

[SkEffect("overlay-tint")]
[SkBackdrop]
struct OverlayTint : IEffect
{
    [SkColor] [SkDefault("#ff7a1a")] float4 tint;
    [SkRange(0.0, 1.0)] [SkDefault("0.8")] float strength;

    float4 shade(EffectInput input)
    {
        return blend<Blend.Overlay>(input.backdrop, sk_premultiply(tint), strength);
    }
};
```

## Related

- [IBlendMode](i-blend-mode.md)
- [blendLinear](blend-linear.md)
- [composite](composite.md)
- [sk_over](sk-over.md)
