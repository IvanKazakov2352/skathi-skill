# screenGradient

> The screen-space gradient of `f` per device pixel, `float2(ddx(f), ddy(f))`: of `input.sd` it points outwards with length about 1. From the 2x2 pixel quad, so call it outside branches and loops.

Source: https://skathi.land/shaders/screen-gradient/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

float2 screenGradient(float f);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `f` | `float` | Any value computed per pixel: `input.sd`, a height, a noise. |

Returns: Units of `f` per pixel. Pass it as the `gradient` of `bevelNormal`; it need not be normalised.

## Behavior

- Derivatives come from the 2 × 2 pixel quad, so call it where every pixel of the quad runs it: not inside a branch or loop that differs between neighbours.
- `Sdf.gradient` from `sk.sdf` gives the same for a field of your own without that constraint, at four evaluations.

## Examples

### Light the element's edge from the top left

```slang
float2 away = normalize(screenGradient(input.sd) + 1e-6);
float lit = saturate(dot(away, float2(-0.7, -0.7))) * saturate(1.0 + input.sd / 4.0);
return float4(1.0, 1.0, 1.0, 1.0) * lit * input.coverage;
```

## Related

- [bevelNormal](bevel-normal.md)
- [normalFromSlope](screen-normal.md)
