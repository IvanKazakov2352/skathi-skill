# gaussian

> A small Gaussian blur of any sampler, 5, 9 or 13 taps wide, with neighbouring taps merged into one bilinear read.

Source: https://skathi.land/shaders/gaussian/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sample;

/// A Gaussian blur of `src` around `px`: `K` is `Gaussian5`, `Gaussian9` or `Gaussian13` (9, 25 or 49 reads). Exact on a texel centre at `scale` 1 (`input.px` is one); `scale` spreads the reads for a wider, sparser blur. For radii past a few pixels, blur a smaller copy: `[SkBackdropRadius]` in an effect, a pyramid from `sk.gpu.sample` in a window.gpu pass.
float4 gaussian<K : IGaussian, S : ISampler>(S src, float2 px, float scale = 1.0);
/// A one-dimensional Gaussian along `direction` (unit, in pixels): `K.taps` reads. Two of them at right angles are not the 2D blur in one pass; it is a streak, for motion or anamorphic glare.
float4 gaussianLine<K : IGaussian, S : ISampler>(S src, float2 px, float2 direction, float scale = 1.0);
/// How far `gaussian<K>` and `gaussianLine<K>` read from `px` at this scale, in pixels.
float gaussianReach<K : IGaussian>(float scale = 1.0);
/// A small Gaussian kernel: binomial weights with neighbouring taps merged into one bilinear read (the linear-sampling trick), `taps` reads per axis.
interface IGaussian
{
    /// Bilinear reads per axis; the 2D kernel reads taps x taps.
    static const int taps;
    /// The i-th read's offset in texels, symmetric about 0.
    static float offset(int i);
    /// The i-th read's weight; the weights sum to 1.
    static float weight(int i);
    /// The farthest texel read, in texels at scale 1.
    static const int extent;
}
/// Binomial 1 4 6 4 1 (sigma 1 px): 3 reads per axis, 9 in all, reach 2 px.
struct Gaussian5 : IGaussian {}
/// Binomial row 8 (sigma 1.41 px): 5 reads per axis, 25 in all, reach 4 px.
struct Gaussian9 : IGaussian {}
/// Binomial row 12 (sigma 1.73 px): 7 reads per axis, 49 in all, reach 6 px.
struct Gaussian13 : IGaussian {}
```

| Parameter | Type | Description |
| --- | --- | --- |
| `src` | `S : ISampler` | What to read: `Backdrop(input)`, `RawBackdrop(input)`, `Content(input)`, `History(input)` or `Image(texture)`. |
| `px` | `float2` | Where, in the source's pixels: `input.px` for the element's samplers. |
| `scale` (optional) | `float` | Spreads the reads: 2 doubles the width with the same reads, sparser. Default: `1.0`. |
| `direction` | `float2` | For `gaussianLine`: a unit direction in pixels. |

Returns: Premultiplied RGBA, the weighted mean of the source; `gaussianReach` returns the reach in pixels.

## Behavior

- Cost: 9, 25 or 49 reads for `Gaussian5`, `Gaussian9` and `Gaussian13`; `gaussianLine` is 3, 5 or 7. `Gaussian13` takes fxc about 0.8 s to compile, the others under 0.4 s.
- Reach: `gaussianReach<K>(scale)`, 3, 5 or 7 px at scale 1: 2, 4 or 6 texels of kernel plus one for the bilinear footprint.
- Exact on texel centres at scale 1, which `input.px` always is. Off-centre reads and `scale` above 1 add the bilinear filter's own small blur.
- `gaussianLine` along an oblique direction is a streak, not the blur rotated; two lines at right angles are not the 2D blur.
- For a blur wider than a few pixels use `[SkBackdropRadius]`: the engine blurs the backdrop once through a downsampled pyramid, which costs the same at any radius. These kernels are for what the pyramid cannot do: a blur of the content or the history, a few pixels of softening on top of the pyramid, or a blur that changes from pixel to pixel.

## Examples

### A blur that grows towards the bottom of the element

```slang
import sk;
import sk.sample;

[SkEffect("tilt-blur")]
struct TiltBlur : IEffect
{
    [SkLength] [SkBackdropReach] [SkDefault("15")] float reach;

    float4 shade(EffectInput input)
    {
        float scale = 1.0 + 1.5 * input.local.y;   // gaussianReach<Gaussian13>(2.5) is 15 px
        return gaussian<Gaussian13>(RawBackdrop(input), input.px, scale);
    }
};
```

## Related

- [box](box.md)
- [disc](disc.md)
- [[SkBackdropRadius]](sk-backdrop-radius.md)
- [[SkBackdropReach]](sk-backdrop-reach.md)
