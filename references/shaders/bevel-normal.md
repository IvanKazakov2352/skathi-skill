# bevelNormal

> The normal of a bevelled rim along any signed distance: round, squircle or flat chamfer, rising over `width` pixels from the edge.

Source: https://skathi.land/shaders/bevel-normal/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
enum BevelProfile { Circle, Squircle, Linear }

float3 bevelNormal(float sd, float2 gradient, float width, BevelProfile profile = BevelProfile.Circle, float height = 1.0);
float bevelHeight(float sd, float width, BevelProfile profile = BevelProfile.Circle);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `sd` | `float` | Signed distance in pixels, negative inside: `input.sd` or a field from `sk.sdf`. |
| `gradient` | `float2` | Its gradient, any length: `screenGradient(input.sd)` or `Sdf.gradient`. |
| `width` | `float` | How far in from the edge the rim reaches, in pixels. |
| `profile` (optional) | `BevelProfile` | `Circle` (quarter round), `Squircle` (flatter top, sharper fall) or `Linear` (chamfer). Default: `Circle`. |
| `height` (optional) | `float` | The rise relative to the width: 0.5 is a lower rim. Default: `1.0`. |

Returns: A unit normal: (0, 0, 1) on the flat top, tilting outwards towards the edge; the circle reaches horizontal on it. `bevelHeight` returns 0 at the edge to 1 at `width` in.

## Behavior

- Written against a plain distance and gradient, so it takes `input.sd`, any `sk.sdf` shape or a distance of your own alike.
- Never divides by the slope, so the vertical edge of the circle profile is finite.

## Examples

### A pillow-shaded button

```slang
float3 n = bevelNormal(input.sd, screenGradient(input.sd), 14.0, BevelProfile.Squircle);
float lit = 0.6 + 0.4 * lambert(n, normalize(float3(-0.5, -0.8, 0.6)));
return float4(0.2, 0.45, 0.9, 1.0) * lit * input.coverage;
```

## Related

- [screenGradient](screen-gradient.md)
- [refractionOffset](refraction-offset.md)
- [Sdf](sdf.md)
