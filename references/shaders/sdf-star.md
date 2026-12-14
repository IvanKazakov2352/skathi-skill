# Sdf.star

> A star of `points` tips `radius` px out and inner corners `innerRadius` px out, one tip straight up.

Source: https://skathi.land/shaders/sdf-star/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float star(float2 p, float radius, int points, float innerRadius);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in pixels from the shape's centre (y down). |
| `radius` | `float` | Centre to tip, pixels. |
| `points` | `int` | 3 or more. |
| `innerRadius` | `float` | Centre to inner corner, pixels, up to `radius`. |

## Behavior

- At an inner radius of `radius · cos(π / points)` the inner corners lie on the edges of `Sdf.polygon(p, radius, points)`, and the star is that polygon.
