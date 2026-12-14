# unpackNormal

> A unit normal from a normal-map texel (rgb 0..1 holding −1..1), y down as pixel space by default; `packNormal` is the inverse.

Source: https://skathi.land/shaders/unpack-normal/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

/// A tangent-space normal from a `[SkLinear]` normal-map texel (rgb 0..1 holding -1..1), y down as in pixel space; `yUp` for maps baked y-up (OpenGL convention). Normalised.
float3 unpackNormal(float4 texel, bool yUp = false);
/// A unit normal as an rgb texel, 0..1: the inverse of `unpackNormal`.
float4 packNormal(float3 n);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `texel` | `float4` | A read of a `[SkLinear]` texture: normal maps hold vectors, not colours. |
| `yUp` (optional) | `bool` | For maps baked with y up (OpenGL convention). Default: `false`. |

Returns: A unit normal, normalised after decoding so filtering and 8-bit steps do not shorten it.

## Examples

### Frosted glass from a normal map

```slang
import sk;
import sk.light;
import sk.sample;

[SkEffect("ribbed-glass")]
struct RibbedGlass : IEffect
{
    [SkLinear] SkTexture normals;
    [SkLength] [SkBackdropReach] [SkDefault("9")] float depth;

    float4 shade(EffectInput input)
    {
        float3 n = unpackNormal(Image(normals, true).at(input.px));
        return displace(Backdrop(input), input.px, n, depth - 1.0);
    }
};
```

## Related

- [displace](displace.md)
- [[SkLinear]](sk-linear.md)
