# radial

> A zoom blur: `N` reads from the point towards `center`, `amount` of the way there.

Source: https://skathi.land/shaders/radial/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 radial<let N : int, S : ISampler>(S src, float2 px, float2 center, float amount);
float radialReach(float2 center, float amount, float2 size);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `N` | `int` | Reads along the ray. |
| `src` | `S : ISampler` | What to read: `Backdrop(input)`, `RawBackdrop(input)`, `Content(input)`, `History(input)` or `Image(texture)`. |
| `px` | `float2` | Where, in the source's pixels: `input.px` for the element's samplers. |
| `center` | `float2` | The point the blur streaks towards, in pixels. |
| `amount` | `float` | 0 is no blur, 0.1 streaks a tenth of the way to the centre. |

Returns: Premultiplied RGBA; `radialReach` is how far outside an element of `size` the reads go: 0 when `center` is inside it.

## Behavior

- Cost: `N` reads.

## Examples

### A zoom towards the element's centre

```slang
return radial<16>(RawBackdrop(input), input.px, input.size * 0.5, 0.12);
```

## Related

- [directional](directional.md)
