# rim

> Rim light: (1 − n·v)^power, bright where the surface turns away from the viewer.

Source: https://skathi.land/shaders/rim/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float rim(float3 normal, float power, float3 toViewer = SK_VIEW);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `normal` | `float3` | Unit surface normal in pixel space: x right, y down, z towards the viewer. |
| `power` | `float` | Higher keeps the light to the outermost edge. |
| `toViewer` (optional) | `float3` | Unit direction towards the viewer. Default: `(0, 0, 1)`. |

Returns: [0, 1].

## Examples

### A thin glowing edge

```slang
float3 n = bevelNormal(input.sd, screenGradient(input.sd), 8.0);
return float4(0.5, 0.8, 1.0, 1.0) * rim(n, 3.0) * input.coverage;
```

## Related

- [fresnelSchlick](fresnel-schlick.md)
