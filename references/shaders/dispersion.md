# dispersion

> Dispersion: a read displaced by `offset`, with red bent `1 + spread` times as far and blue `1 − spread`, as glass bends short wavelengths more.

Source: https://skathi.land/shaders/dispersion/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sample;

/// Dispersion: a read displaced by `offset` with red bent `1 + spread` times as far and blue `1 - spread`, as glass bends short wavelengths more. 3 reads.
float4 dispersion<S : ISampler>(S src, float2 px, float2 offset, float spread);
/// How far `dispersion` reads from `px`, in pixels.
float dispersionReach(float2 offset, float spread);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `src` | `S : ISampler` | What to read: `Backdrop(input)`, `RawBackdrop(input)`, `Content(input)`, `History(input)` or `Image(texture)`. |
| `px` | `float2` | Where, in the source's pixels: `input.px` for the element's samplers. |
| `offset` | `float2` | The displacement of green, in pixels: `refractionOffset` from `sk.light`. |
| `spread` | `float` | The relative difference between red and blue: 0.1 is subtle. |

Returns: Premultiplied RGBA; alpha the largest of the three reads'.

## Behavior

- Cost: 3 reads. Reach: `dispersionReach(offset, spread)` is `|offset| × (1 + spread) + 1` px.

## Examples

### A rainbow rim from the element's edge

```slang
float2 inward = -screenGradient(input.sd);   // sk.light
float rim = saturate(1.0 + input.sd / 10.0);
return dispersion(RawBackdrop(input), input.px, inward * 8.0 * rim, 0.15);
```

## Related

- [chromatic](chromatic.md)
- [displace](displace.md)
- [refractionOffset](refraction-offset.md)
