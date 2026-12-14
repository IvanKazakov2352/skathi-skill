# refractionOffset

> Where to read what lies behind glass of this normal and thickness: the view ray refracted by Snell's law and carried to the back face, as a pixel offset.

Source: https://skathi.land/shaders/refraction-offset/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

float2 refractionOffset(float3 normal, float thickness, float ior = 1.5);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `normal` | `float3` | Unit surface normal in pixel space: x right, y down, z towards the viewer. |
| `thickness` | `float` | How deep the glass is, in pixels. |
| `ior` (optional) | `float` | Index of refraction: 1.5 glass, 1.33 water. Default: `1.5`. |

Returns: A pixel offset to add to `input.px`: 0 on the flat top, at most `thickness × √(ior² − 1)` (1.12 × thickness for glass) where the normal lies flat.

## Behavior

- A convex rim reads from further in, as a real lens does; negate the offset for the outward pull of a meniscus.
- The one call between `bevelNormal` and the `sk.sample` kernels: `displace(src, px, refractionOffset(n, t))`, or `dispersion` for coloured fringes.
- Reach: give `[SkBackdropReach]` the largest offset plus the kernel's own reach.

## Examples

### A lens

```slang
import sk;
import sk.light;
import sk.sample;

[SkEffect("lens")]
struct Lens : IEffect
{
    [SkLength] [SkDefault("20")] float thickness;
    [SkLength] [SkBackdropReach] [SkDefault("24")] float reach;   // 1.12 x thickness + 1

    float4 shade(EffectInput input)
    {
        float3 n = bevelNormal(input.sd, screenGradient(input.sd), min(input.size.x, input.size.y) * 0.5);
        return displace(RawBackdrop(input), input.px, refractionOffset(n, thickness)) * input.coverage;
    }
};
```

## Related

- [refractDirection](refract-direction.md)
- [bevelNormal](bevel-normal.md)
- [displace](displace.md)
- [dispersion](dispersion.md)
