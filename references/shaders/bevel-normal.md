# bevelNormal

> The normal of a bevelled rim along any signed distance: round, squircle or flat chamfer, rising over `width` pixels from the edge.

Source: https://skathi.land/shaders/bevel-normal/

- Kind: Function (sk.light)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.light;

/// The unit normal of a bevelled rim: `sd` a signed distance in pixels (negative inside), `gradient` its gradient (any length; `screenGradient(input.sd)`, `Sdf.gradient`), `width` the rim's width in pixels and `height` its rise relative to the width. (0, 0, 1) on the flat top.
float3 bevelNormal(float sd, float2 gradient, float width, BevelProfile profile = BevelProfile.Circle, float height = 1.0);
/// The cross-section of a bevel, from the edge inwards.
enum BevelProfile { Circle, Squircle, Linear, }
/// The bevel's height, 0 at the edge to 1 at `width` pixels in and beyond; 0 outside the shape. `sd` is a signed distance in pixels, negative inside (`input.sd`).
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
