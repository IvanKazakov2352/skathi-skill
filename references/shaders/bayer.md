# bayer

> The ordered (Bayer) threshold of a pixel in a `size` x `size` matrix, `size` 2, 4 or 8: `(index + 0.5) / size^2`, in (0, 1). Integer maths: the same on every backend.

Source: https://skathi.land/shaders/bayer/

- Kind: Function (sk.noise)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.noise;

float bayer(float2 px, int size = 8);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `px` | `float2` | The pixel, `input.px`. |
| `size` (optional) | `int` | The matrix: 2, 4 or 8. Default: `8`. |

Returns: `(index + 0.5) / size²`, in (0, 1): the 64 values of the 8 × 8 matrix are 1/128 to 127/128.

## Behavior

- Integer maths: the same on every backend. Cost: a few bit operations.

## Examples

### A one-bit retro fade

```slang
import sk;
import sk.noise;

[SkEffect("one-bit")]
[SkBackdrop]
struct OneBit : IEffect
{
    float4 shade(EffectInput input)
    {
        float l = dot(input.backdrop.rgb, float3(0.2126, 0.7152, 0.0722));
        float on = step(bayer(input.px, 4), l);
        return float4(on, on, on, 1.0) * input.coverage;
    }
};
```

## Related

- [ign](ign.md)
- [r2](r2.md)
- [dither](dither.md)
