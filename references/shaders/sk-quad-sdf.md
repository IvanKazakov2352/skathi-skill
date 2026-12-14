# sk_quad_sdf

> Signed distance to a rounded rect, negative inside; `sk_shaped_quad_sdf` adds CSS `corner-shape`.

Source: https://skathi.land/shaders/sk-quad-sdf/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

/// Signed distance to a rounded rect. Negative inside, 0 on the edge.
float sk_quad_sdf(float2 point, SkBounds bounds, SkCorners radii);
/// `sk_quad_sdf` with CSS `corner-shape`; a round corner is `sk_quad_sdf`'s.
float sk_shaped_quad_sdf(float2 point, SkBounds bounds, SkCorners radii, SkCornerShapes shapes);
```
