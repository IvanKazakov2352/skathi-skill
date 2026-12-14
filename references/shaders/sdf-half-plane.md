# Sdf.halfPlane

> Everything behind the line through `point` facing `normal`: negative on the side `normal` points away from.

Source: https://skathi.land/shaders/sdf-half-plane/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float halfPlane(float2 p, float2 point, float2 normal);
```

## Behavior

- `normal` need not be unit length. Intersect half-planes for any convex polygon.
