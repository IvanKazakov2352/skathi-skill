# lambert

> Diffuse terms: `lambert` (max(n·l, 0)), `wrapLambert` that wraps past the terminator, and `lobe`, a cheap glint.

Source: https://skathi.land/shaders/lambert/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float lambert(float3 normal, float3 toLight);
float wrapLambert(float3 normal, float3 toLight, float wrap);
float lobe(float3 normal, float3 toLight, float exponent);   // max(n . l, 0)^exponent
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
