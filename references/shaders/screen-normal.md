# normalFromSlope

> A unit normal from a height field's slope, or from a height known only per pixel through its screen-space derivatives.

Source: https://skathi.land/shaders/screen-normal/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float3 normalFromSlope(float2 slope, float strength = 1.0);
float3 screenNormal(float height, float strength = 1.0);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `slope` | `float2` | (dh/dx, dh/dy): height units per pixel, `fbmDerivatives(...).yz` scaled to pixels. |
| `height` | `float` | For `screenNormal`: the height at this pixel. |
| `strength` (optional) | `float` | Multiplies the slope: steeper relief. Default: `1.0`. |

Returns: A unit normal, tilted down the slope; (0, 0, 1) on flat ground.

## Behavior

- `screenNormal` uses `screenGradient`, with its restriction to quad-uniform code.

## Examples

### Embossed noise

```slang
float3 h = fbmDerivatives<Simplex>(input.px / 50.0, 4.0);   // sk.noise
float3 n = normalFromSlope(h.yz / 50.0, 20.0);
float lit = lambert(n, normalize(float3(-1.0, -1.0, 1.0)));
return float4(lit, lit, lit, 1.0) * input.coverage;
```

## Related

- [heightNormal](height-normal.md)
- [screenGradient](screen-gradient.md)
