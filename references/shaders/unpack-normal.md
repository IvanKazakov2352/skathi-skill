# unpackNormal

> A unit normal from a normal-map texel (rgb 0..1 holding −1..1), y down as pixel space by default; `packNormal` is the inverse.

Source: https://skathi.land/shaders/unpack-normal/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float3 unpackNormal(float4 texel, bool yUp = false);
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
