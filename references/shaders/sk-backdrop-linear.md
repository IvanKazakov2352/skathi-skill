# [SkBackdropLinear]

> The effect works in linear light: its backdrop arrives linear and extended, and its result is read back so.

Source: https://skathi.land/shaders/sk-backdrop-linear/

- Kind: Attribute (sk)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

[SkBackdropLinear]
```

## Behavior

- `input.backdrop`, `backdropAt`, `rawBackdropAt` and `pageBackdropAt` return premultiplied linear light: 1.0 is SDR white, an HDR highlight keeps its value above it, and values below 0 are colours outside sRGB. On macOS with a Display P3 window the primaries are Display P3.
- The `[SkBackdropRadius]` blur is taken in linear light in half float, so a bright highlight spreads as light does instead of as sRGB codes.
- What `shade` returns is premultiplied linear light, not cut at SDR white; alpha is still clamped to 0..1. `return input.backdrop;` is an exact identity in SDR and HDR windows.
- `input.content`, `history` and `SkTexture` images stay sRGB-encoded; `sk_frame_to_linear` converts them.
- Implies `[SkBackdrop]`.

## Examples

### Usage

```slang
[SkBackdropLinear]
struct MyEffect : IEffect { ... };
```

### Frosted glass that keeps HDR highlights

```slang
import sk;
import sk.tone;

[SkEffect("hdr-glass")]
[SkBackdropLinear]
struct HdrGlass : IEffect
{
    [SkLength] [SkBackdropRadius] [SkDefault("16")] float radius;

    float4 shade(EffectInput input)
    {
        // Highlights up to 2x SDR white pass as they are, brighter ones roll off below 6x.
        float4 light = input.backdrop;
        float3 straight = light.rgb / max(light.a, 1e-4);
        return float4(softClip(straight, 2.0, 6.0) * light.a, light.a);
    }
};
```

## Related

- [[SkBackdrop]](sk-backdrop.md)
- [sk_frame_to_linear](sk-frame-to-linear.md)
- [softClip](tone-soft-clip.md)
