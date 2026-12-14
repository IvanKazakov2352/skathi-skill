# blinnPhong

> Blinn-Phong specular: max(n . h, 0)^shininess, h halfway between light and viewer. Range [0, 1]; not energy-normalised (raise the intensity with the shininess yourself).

Source: https://skathi.land/shaders/blinn-phong/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

float blinnPhong(float3 normal, float3 toLight, float shininess, float3 toViewer = SK_VIEW);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `normal` | `float3` | Unit surface normal in pixel space: x right, y down, z towards the viewer. |
| `toLight` | `float3` | Unit direction from the surface towards the light: `Light.towards`. |
| `shininess` | `float` | The exponent: 20 broad, 200 a pin-point. |
| `toViewer` (optional) | `float3` | Unit direction towards the viewer. Default: `(0, 0, 1)`. |

Returns: [0, 1]. Not energy-normalised: raise the intensity with the shininess yourself.

## Behavior

- Where the base is 0, as for a light behind the surface, the result is 0 for a positive exponent and 1 for an exponent of 0 on every backend; the same holds for `lobe`, `rim` and `anisotropic`. The built-in `pow` goes through `log2(0)` there, which fast maths leaves undefined.

## Examples

### A highlight on a glass rim

```slang
float3 n = bevelNormal(input.sd, screenGradient(input.sd), 16.0);
float h = blinnPhong(n, normalize(float3(-0.5, -0.7, 0.6)), 80.0);
return addLight(float4(0.0, 0.0, 0.0, 0.0), h) * input.coverage;
```

## Related

- [ggx](ggx.md)
- [lambert](lambert.md)
