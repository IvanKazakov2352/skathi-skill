# sk_quad_sdf

> Signed distance to a rounded rect, negative inside; `sk_shaped_quad_sdf` adds CSS `corner-shape`.

Source: https://skathi.land/shaders/sk-quad-sdf/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float sk_quad_sdf(float2 point, SkBounds bounds, SkCorners radii);
float sk_shaped_quad_sdf(float2 point, SkBounds bounds, SkCorners radii, SkCornerShapes shapes);
```
