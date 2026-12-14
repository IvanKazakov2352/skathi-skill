# dither

> Triangular-PDF dither: ±1 quantisation step of noise per channel, so a smooth gradient written to an 8-bit target shows no bands.

Source: https://skathi.land/shaders/dither/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

/// `rgb` plus triangular (TPDF) noise of +-1 step of 1/levels per channel, so a smooth gradient quantised to `levels` shows no bands. Use on what `shade` returns (sRGB-encoded, 255 steps).
float3 dither(float3 rgb, float2 px, float levels = 255.0);
/// `dither` with a different pattern every frame (`frame` a whole frame count).
float3 dither(float3 rgb, float2 px, float frame, float levels);
/// A uniform value in [0, 1) reshaped to a triangular distribution in (-1, 1), mean 0.
float triangular(float u);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `rgb` | `float3` | The colour as it will be stored: sRGB-encoded, what `shade` returns. |
| `px` | `float2` | The pixel, `input.px`. |
| `frame` | `float` | A whole frame count, for a pattern that changes every frame. |
| `levels` (optional) | `float` | Steps of the target: 255 for 8 bits. Default: `255.0`. |

Returns: `rgb` plus noise in (−1, 1) / `levels` per channel, mean 0; not clamped.

## Behavior

- Triangular noise of two steps' width makes the quantisation error independent of the signal, which uniform noise of one step does not: no bands and no brightness-dependent grain.
- Apply it last, to premultiplied rgb, after any maths that could stretch a gradient.
- Cost: one `pcg3d`.

## Examples

### A long, band-free gradient

```slang
float3 rgb = lerp(float3(0.10, 0.11, 0.14), float3(0.16, 0.17, 0.21), input.local.y);
return float4(dither(rgb, input.px), 1.0) * input.coverage;
```

## Related

- [ign](ign.md)
- [bayer](bayer.md)
