# sharpen

> Unsharp masking: `px` pushed away from its 3x3 tent blur by `amount` (0.5 subtle, 2 strong). 5 reads, reach 2 px. Negative results are clamped to 0.

Source: https://skathi.land/shaders/sharpen/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sample;

float4 sharpen<S : ISampler>(S src, float2 px, float amount);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `src` | `S : ISampler` | What to read: `Backdrop(input)`, `RawBackdrop(input)`, `Content(input)`, `History(input)` or `Image(texture)`. |
| `px` | `float2` | Where, in the source's pixels: `input.px` for the element's samplers. |
| `amount` | `float` | 0.5 is subtle, 2 strong. |

Returns: Premultiplied RGBA; negative results are clamped to 0.

## Behavior

- Cost: 5 reads (the tent from four bilinear reads). Reach: 2 px.
- It amplifies noise as much as detail: dithered gradients get grainier.

## Examples

### Crisper content

```slang
return sharpen(RawBackdrop(input), input.px, 0.8);
```

## Related

- [catmullRom](catmull-rom.md)
- [gaussian](gaussian.md)
