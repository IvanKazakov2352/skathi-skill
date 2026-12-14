# lambert

> Diffuse terms: `lambert` (max(n·l, 0)), `wrapLambert` that wraps past the terminator, and `lobe`, a cheap glint.

Source: https://skathi.land/shaders/lambert/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

/// Lambert's diffuse term: max(n . l, 0). Range [0, 1].
float lambert(float3 normal, float3 toLight);
/// Diffuse light that wraps past the terminator by `wrap` (0 is Lambert, 1 lights half the back): a soft light for a pseudo-3D bevel. Range [0, 1].
float wrapLambert(float3 normal, float3 toLight, float wrap);
/// A glint where the normal faces the light: max(n . l, 0)^exponent. Range [0, 1].
float lobe(float3 normal, float3 toLight, float exponent);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `normal` | `float3` | Unit surface normal in pixel space: x right, y down, z towards the viewer. |
| `toLight` | `float3` | Unit direction from the surface towards the light: `Light.towards`. |
| `wrap` | `float` | 0 is Lambert; 1 lights half the back. Soft light for a pseudo-3D rim. |
| `exponent` | `float` | For `lobe`: the higher, the tighter the glint. |

Returns: [0, 1].

## Examples

### A soft-lit bevel

```slang
float3 n = bevelNormal(input.sd, screenGradient(input.sd), 10.0);
float lit = wrapLambert(n, normalize(float3(-0.4, -0.7, 0.6)), 0.5);
return float4(lit, lit, lit, 1.0) * input.coverage;
```

## Related

- [blinnPhong](blinn-phong.md)
- [Light](light.md)
