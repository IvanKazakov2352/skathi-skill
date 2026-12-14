# mirrorRepeat

> Point folding for mirrored effects: `mirrorRepeat` folds into a rectangle like a mirrored-repeat sampler, `kaleidoscope` into one wedge of `segments`.

Source: https://skathi.land/shaders/mirror-repeat/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sample;

/// `p` folded into [0, size] by mirroring at each edge, as a mirrored-repeat sampler addresses.
float2 mirrorRepeat(float2 p, float2 size);
/// `p` folded into one wedge of a kaleidoscope of `segments` mirrored wedges about `center`, the first starting at `rotation` radians: sample there.
float2 kaleidoscope(float2 p, float2 center, int segments, float rotation = 0.0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in pixels. |
| `size` | `float2` | The rectangle to fold into, from the origin. |
| `center, segments, rotation` | `float2, int, float` | The kaleidoscope's centre, its count of mirrored wedges, and where the first starts, in radians. |

Returns: The folded point: read the source there.

## Behavior

- No reads of their own: pass the result to `src.at` or a kernel.
- `kaleidoscope` returns the centre itself for the centre, on every backend.

## Examples

### A six-fold kaleidoscope of the content

```slang
import sk;
import sk.sample;

[SkEffect("kaleido")]
[SkContent]
struct Kaleido : IEffect
{
    float4 shade(EffectInput input)
    {
        float2 p = kaleidoscope(input.px, input.size * 0.5, 6);
        return Content(input).at(p);
    }
};
```

## Related

- [pixelate](pixelate.md)
