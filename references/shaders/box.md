# box

> A box (mean) blur over a square of half-width `radius` pixels, from 4 × 4 bilinear reads.

Source: https://skathi.land/shaders/box/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 box<S : ISampler>(S src, float2 px, float radius);
float boxReach(float radius);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `src` | `S : ISampler` | What to read: `Backdrop(input)`, `RawBackdrop(input)`, `Content(input)`, `History(input)` or `Image(texture)`. |
| `px` | `float2` | Where, in the source's pixels: `input.px` for the element's samplers. |
| `radius` | `float` | Half the square's side, in pixels. |

Returns: Premultiplied RGBA; `boxReach` is `0.75 × radius + 1` px.

## Behavior

- Cost: 16 reads at any radius.
- Exact at `radius` 2; beyond, each read stands for a larger square, and past about 6 px the result turns grainy. Use the pyramid for wide blurs.

## Examples

### A 4 px box blur of the backdrop

```slang
return box(RawBackdrop(input), input.px, 4.0) * input.coverage;
```

## Related

- [gaussian](gaussian.md)
- [disc](disc.md)
