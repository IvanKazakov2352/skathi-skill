# pixelate

> A mosaic: each `cell`-pixel square shows the colour at its centre. `cellCenter` gives that centre for reads of your own.

Source: https://skathi.land/shaders/pixelate/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sample;

/// A pixelated (mosaic) source: the colour at the centre of each `cell`-pixel square. 1 read.
float4 pixelate<S : ISampler>(S src, float2 px, float2 cell);
/// The centre of the `cell`-pixel square holding `px`: read there for a mosaic.
float2 cellCenter(float2 px, float2 cell);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `src` | `S : ISampler` | What to read: `Backdrop(input)`, `RawBackdrop(input)`, `Content(input)`, `History(input)` or `Image(texture)`. |
| `px` | `float2` | Where, in the source's pixels: `input.px` for the element's samplers. |
| `cell` | `float2` | The square's size, in pixels. |

Returns: Premultiplied RGBA.

## Behavior

- Cost: 1 read. Reach: half a cell plus 1 px.

## Examples

### A 12 px mosaic

```slang
return pixelate(RawBackdrop(input), input.px, float2(12.0, 12.0)) * input.coverage;
```

## Related

- [mirrorRepeat](mirror-repeat.md)
