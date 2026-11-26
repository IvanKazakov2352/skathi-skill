# ign

> Interleaved gradient noise (Jimenez 2014): a cheap per-pixel threshold whose 3 × 3 neighbourhoods are well spread, optionally moving every frame.

Source: https://skathi.land/shaders/ign/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float ign(float2 px);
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
