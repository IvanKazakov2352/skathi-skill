# fresnelSchlick

> How much light a surface reflects at an angle: Schlick's approximation, the exact dielectric formula, and the normal-incidence reflectance from an index of refraction.

Source: https://skathi.land/shaders/fresnel-schlick/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

/// Schlick's Fresnel approximation: the reflected fraction at an angle whose cosine is `cosTheta` (clamped to 0..1). Range [f0, 1].
float fresnelSchlick(float cosTheta, float f0);
/// The exact Fresnel reflectance of unpolarised light from the outside medium into one `eta` times as refractive (n2 / n1), at incidence cosine `cosI`. 1 past the critical angle. Range [0, 1].
float fresnelDielectric(float cosI, float eta);
/// The reflectance at normal incidence between two media: ((n1 - n2) / (n1 + n2))^2. 0.04 for glass (1.5) in air.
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
