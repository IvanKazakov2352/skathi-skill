# edgeOcclusion

> Ambient occlusion near an edge: 1 on it, falling to 0 by about 3 x `radius` inside, as light is shut out of a corner. exp(sd / radius) for sd <= 0. Range [0, 1].

Source: https://skathi.land/shaders/edge-occlusion/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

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
