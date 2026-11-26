# anisotropic

> A Kajiya-Kay anisotropic highlight: a streak across the grooves of brushed metal or hair.

Source: https://skathi.land/shaders/anisotropic/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float anisotropic(float3 normal, float3 toLight, float3 tangent, float exponent, float3 toViewer = SK_VIEW);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `normal` | `float3` | Unit surface normal in pixel space: x right, y down, z towards the viewer. |
| `toLight` | `float3` | Unit direction from the surface towards the light: `Light.towards`. |
| `tangent` | `float3` | Unit direction along the grooves. |
| `exponent` | `float` | The streak's tightness. |
| `toViewer` (optional) | `float3` | Unit direction towards the viewer. Default: `(0, 0, 1)`. |

Returns: [0, 1]: sin(t, h)^exponent times n·l.

## Examples

### Brushed metal

```slang
float3 n = float3(0.0, 0.0, 1.0);
float3 l = normalize(float3(input.local.x - 0.5, -0.5, 0.6));
float s = anisotropic(n, l, float3(1.0, 0.0, 0.0), 40.0);
return float4(float3(0.55, 0.57, 0.6) + s * 0.4, 1.0) * input.coverage;
```

## Related

- [blinnPhong](blinn-phong.md)
