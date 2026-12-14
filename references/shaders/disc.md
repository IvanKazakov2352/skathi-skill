# disc

> A disc (bokeh) blur: `N` reads on a golden-angle spiral, evenly covering a disc of `radius` pixels.

Source: https://skathi.land/shaders/disc/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sample;

/// A disc (bokeh) blur of `radius` pixels: `N` reads on a golden-angle (Vogel) spiral, even over the disc. 16 to 32 hide the pattern on a smooth source.
float4 disc<let N : int, S : ISampler>(S src, float2 px, float radius);
/// How far `disc` reads from `px`, in pixels.
float discReach(float radius);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `N` | `int` | Reads: 16 to 32 hide the spiral on a smooth source. |
| `src` | `S : ISampler` | What to read: `Backdrop(input)`, `RawBackdrop(input)`, `Content(input)`, `History(input)` or `Image(texture)`. |
| `px` | `float2` | Where, in the source's pixels: `input.px` for the element's samplers. |
| `radius` | `float` | The disc's radius, in pixels. |

Returns: Premultiplied RGBA; `discReach` is `radius + 1` px.

## Behavior

- Cost: `N` reads; `disc<32>` takes fxc about 0.5 s to compile.
- Bright points spread into discs rather than Gaussian blobs: the look of a camera lens out of focus.

## Examples

### Out of focus

```slang
import sk;
import sk.sample;

[SkEffect("bokeh")]
struct Bokeh : IEffect
{
    [SkLength] [SkDefault("8")] float radius;
    [SkLength] [SkBackdropReach] [SkDefault("9")] float reach;   // discReach(radius)

    float4 shade(EffectInput input)
    {
        return disc<24>(RawBackdrop(input), input.px, radius) * input.coverage;
    }
};
```

## Related

- [gaussian](gaussian.md)
- [box](box.md)
