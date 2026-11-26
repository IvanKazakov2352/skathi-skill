# directional

> A motion blur: `N` even reads along a segment of `delta` pixels centred on the point.

Source: https://skathi.land/shaders/directional/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float4 directional<let N : int, S : ISampler>(S src, float2 px, float2 delta);
float directionalReach(float2 delta);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `N` | `int` | Reads along the segment. |
| `src` | `S : ISampler` | What to read: `Backdrop(input)`, `RawBackdrop(input)`, `Content(input)`, `History(input)` or `Image(texture)`. |
| `px` | `float2` | Where, in the source's pixels: `input.px` for the element's samplers. |
| `delta` | `float2` | The whole segment, in pixels: half of it each way. |

Returns: Premultiplied RGBA; `directionalReach` is `|delta| / 2 + 1` px.

## Behavior

- Cost: `N` reads. Keep the spacing `|delta| / N` near 1 px or below for a smooth streak.

## Examples

### A horizontal whoosh

```slang
return directional<12>(RawBackdrop(input), input.px, float2(12.0, 0.0));
```

## Related

- [radial](radial.md)
- [gaussian](gaussian.md)
