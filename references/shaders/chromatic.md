# chromatic

> Chromatic aberration: red read shifted one way, blue the other, green in place; a fixed shift or one growing from a centre.

Source: https://skathi.land/shaders/chromatic/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sample;

/// Chromatic aberration: red read `shift` pixels one way, blue the other, green at `px`. 3 reads.
float4 chromatic<S : ISampler>(S src, float2 px, float2 shift);
/// Lens-like chromatic aberration growing from `center`: the shift is `(px - center) * amount`. 3 reads.
float4 chromaticRadial<S : ISampler>(S src, float2 px, float2 center, float amount);
/// How far `chromatic` reads from `px`, in pixels.
float chromaticReach(float2 shift);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `src` | `S : ISampler` | What to read: `Backdrop(input)`, `RawBackdrop(input)`, `Content(input)`, `History(input)` or `Image(texture)`. |
| `px` | `float2` | Where, in the source's pixels: `input.px` for the element's samplers. |
| `shift` | `float2` | Red's offset in pixels; blue gets the opposite. |
| `center, amount` | `float2, float` | For `chromaticRadial`: the shift is `(px - center) * amount`. |

Returns: Premultiplied RGBA. Alpha is the largest of the three reads' alphas, so a fringe keeps its colour over transparency.

## Behavior

- Cost: 3 reads. Reach: `chromaticReach(shift)` is `|shift| + 1` px.

## Examples

### A lens fringe

```slang
return chromaticRadial(RawBackdrop(input), input.px, input.size * 0.5, 0.02);
```

## Related

- [dispersion](dispersion.md)
