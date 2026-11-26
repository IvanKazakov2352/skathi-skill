# edgeOcclusion

> Ambient-occlusion-like darkening near an edge: 1 on it, fading to 0 about three radii in.

Source: https://skathi.land/shaders/edge-occlusion/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float edgeOcclusion(float sd, float radius);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `sd` | `float` | Signed distance in pixels, negative inside. |
| `radius` | `float` | The falloff, in pixels. |

Returns: [0, 1]: exp(sd / radius) inside, 1 outside.

## Examples

### A recessed well

```slang
float ao = edgeOcclusion(input.sd, 6.0);
return float4(float3(0.9, 0.9, 0.92) * (1.0 - 0.4 * ao), 1.0) * input.coverage;
```

## Related

- [dropShadow](drop-shadow.md)
