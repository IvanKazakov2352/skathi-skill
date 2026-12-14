# composite

> Porter-Duff `Op` of premultiplied `above` (the source) with premultiplied `below` (the backdrop).

Source: https://skathi.land/shaders/composite/

- Kind: Function (sk.blend)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.blend;

/// Porter-Duff `Op` of premultiplied `above` (the source) with premultiplied `below` (the backdrop).
float4 composite<Op : ICompositeOp>(float4 below, float4 above);
/// `composite<Op>` on `Color`s, in sRGB-encoded values.
Color composite<Op : ICompositeOp>(Color below, Color above);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `Op` | `ICompositeOp` | `Composite.SourceOver`, `Composite.DestinationOut`, … (see the list). |
| `below` | `float4` | The backdrop (the destination), premultiplied. |
| `above` | `float4` | The source, premultiplied. |

Returns: `above × Fa + below × Fb` for colour and alpha alike, with the operator's factors.

## Behavior

- These are the operators of canvas `globalCompositeOperation` and CSS `mask-composite`, plus Level 2's `plus-lighter` and `plus-darker`.
- `composite<Composite.SourceOver>` is `sk_over`.

## Examples

### Punch the content out where a mask is

```slang
import sk;
import sk.blend;

[SkEffect("punch")]
[SkContent]
struct Punch : IEffect
{
    [SkLength] [SkDefault("20")] float radius;

    float4 shade(EffectInput input)
    {
        float hole = saturate(radius - length(input.px - input.size * 0.5));
        return composite<Composite.DestinationOut>(input.content, float4(0.0, 0.0, 0.0, hole));
    }
};
```

## Related

- [ICompositeOp](i-composite-op.md)
- [blend](blend.md)
- [sk_over](sk-over.md)
