# ign

> Interleaved gradient noise (Jimenez 2014) at a pixel, in [0, 1): a cheap screen-space pattern whose 3x3 neighbourhoods are well spread. Float arithmetic: may differ by an ulp across GPUs.

Source: https://skathi.land/shaders/ign/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

/// Interleaved gradient noise (Jimenez 2014) at a pixel, in [0, 1): a cheap screen-space pattern whose 3x3 neighbourhoods are well spread. Float arithmetic: may differ by an ulp across GPUs.
float ign(float2 px);
/// Interleaved gradient noise that moves every frame (`frame` a whole frame count), for temporal accumulation.
float ign(float2 px, float frame);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `px` | `float2` | The pixel, `input.px`. |
| `frame` (optional) | `float` | A whole frame count: the pattern moves by a fixed step each frame. |

Returns: [0, 1).

## Behavior

- Float arithmetic: a value may differ by an ulp between GPUs. Use `bayer` or `hash` where exact agreement matters.
- Cost: a dot product and two `frac`s.

## Examples

### A soft-edge threshold

```slang
float edge = saturate(-input.sd / 12.0);
return float4(1.0, 1.0, 1.0, 1.0) * step(ign(input.px), edge) * input.coverage;
```

## Related

- [r2](r2.md)
- [bayer](bayer.md)
- [dither](dither.md)
