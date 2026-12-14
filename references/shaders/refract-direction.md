# refractDirection

> Snell's law: the unit direction `incident` (travelling towards the surface) continues in after crossing `normal` (unit, facing the incident side), `eta` = n1 / n2. Zero on total internal reflection.

Source: https://skathi.land/shaders/refract-direction/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

float3 refractDirection(float3 incident, float3 normal, float eta);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `incident` | `float3` | Unit direction the ray travels in, towards the surface. |
| `normal` | `float3` | Unit normal facing the incident side. |
| `eta` | `float` | n1 / n2: 1 / 1.5 from air into glass. |

Returns: The unit refracted direction, or (0, 0, 0) on total internal reflection.

## Behavior

- HLSL's `refract`, with the total internal reflection case defined the same on every backend.

## Examples

### How far a ray through 20 px of water moves sideways

```slang
float3 n = normalize(float3(0.3, 0.0, 1.0));
float3 t = refractDirection(float3(0.0, 0.0, -1.0), n, 1.0 / 1.33);
float2 shift = t.xy / -t.z * 20.0;
return RawBackdrop(input).at(input.px + shift);   // sk.sample
```

## Related

- [refractionOffset](refraction-offset.md)
