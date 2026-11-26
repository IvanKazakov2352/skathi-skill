# screenGradient

> The gradient of a value per device pixel from the GPU's pixel-quad derivatives: of `input.sd` it points out of the element with length about 1.

Source: https://skathi.land/shaders/screen-gradient/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
import sk.light;

float2 screenGradient(float f);   // float2(ddx(f), ddy(f))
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
