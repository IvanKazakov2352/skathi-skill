# uvToPx

> A window UV (`input.uv` space) as a point in the element's pixels, the space kernels take.

Source: https://skathi.land/shaders/uv-to-px/

- Kind: Function (sk.sample)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sample;

float2 uvToPx(EffectInput input, float2 uv);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `input` | `EffectInput` | The effect's input. |
| `uv` | `float2` | A window UV. |

Returns: The same point in device pixels of the element: `uvToPx(input, input.uv)` is `input.px`.

## Examples

### Blur around a point given as a UV

```slang
float2 at = uvToPx(input, input.uv + float2(0.01, 0.0));
return gaussian<Gaussian5>(RawBackdrop(input), at);
```

## Related

- [ISampler](i-sampler.md)
