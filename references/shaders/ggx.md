# ggx

> Physically based specular: Cook-Torrance with the GGX distribution, height-correlated Smith visibility and Schlick Fresnel, times n·l.

Source: https://skathi.land/shaders/ggx/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

float ggx(float3 normal, float3 toLight, float roughness, float f0, float3 toViewer = SK_VIEW);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `normal` | `float3` | Unit surface normal in pixel space: x right, y down, z towards the viewer. |
| `toLight` | `float3` | Unit direction from the surface towards the light: `Light.towards`. |
| `roughness` | `float` | Perceptual, 0 (mirror) to 1; alpha = roughness², at least 0.002. |
| `f0` | `float` | Reflectance head-on: `f0FromIor(1.5)` for glass. |
| `toViewer` (optional) | `float3` | Unit direction towards the viewer. Default: `(0, 0, 1)`. |

Returns: ≥ 0: the light reflected towards the viewer per unit radiance. Peaks well above 1 for smooth surfaces; multiply by the light's radiance.

## Behavior

- Cost: about 25 arithmetic operations, one square root and one division.
- Computes 1 − (n·h)² as |n × h|², which keeps the highlight's peak exact in single precision at low roughness.

## Examples

### A glossy chip

```slang
float3 n = bevelNormal(input.sd, screenGradient(input.sd), 20.0);
float s = ggx(n, normalize(float3(-0.4, -0.6, 0.7)), 0.25, 0.04);
return addLight(float4(0.05, 0.08, 0.14, 1.0), s * 0.5) * input.coverage;
```

## Related

- [blinnPhong](blinn-phong.md)
- [Surface](surface.md)
- [fresnelSchlick](fresnel-schlick.md)
