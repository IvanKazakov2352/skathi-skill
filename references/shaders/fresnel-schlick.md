# fresnelSchlick

> How much light a surface reflects at an angle: Schlick's approximation, the exact dielectric formula, and the normal-incidence reflectance from an index of refraction.

Source: https://skathi.land/shaders/fresnel-schlick/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float fresnelSchlick(float cosTheta, float f0);
float fresnelDielectric(float cosI, float eta);
float f0FromIor(float ior, float outside = 1.0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `cosTheta, cosI` | `float` | The cosine between the normal and the view (or light) direction: `n.z` for the viewer straight ahead. |
| `f0` | `float` | The reflectance head-on: 0.04 for glass, `f0FromIor(1.5)`. |
| `eta` | `float` | The ratio n2 / n1 of the indices: 1.5 from air into glass. |
| `ior, outside` (optional) | `float` | For `f0FromIor`: the material's index and the surrounding medium's. Default: `outside 1.0`. |

Returns: `fresnelSchlick` in [f0, 1]; `fresnelDielectric` in [0, 1], 1 past the critical angle; `f0FromIor` is ((n1 − n2) / (n1 + n2))², 0.04 for 1.5.

## Behavior

- Schlick is within about 1 % of the exact formula for glass and cheaper: a few multiplies against a square root and two divisions.

## Examples

### A rim that brightens at grazing angles

```slang
float3 n = bevelNormal(input.sd, screenGradient(input.sd), 12.0);
float f = fresnelSchlick(n.z, f0FromIor(1.5));
return float4(1.0, 1.0, 1.0, 1.0) * f * input.coverage;
```

## Related

- [rim](rim.md)
- [Surface](surface.md)
