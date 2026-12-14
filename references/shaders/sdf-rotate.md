# Sdf.rotate

> The point as a shape turned by `radians` (clockwise on screen) sees it.

Source: https://skathi.land/shaders/sdf-rotate/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float2 rotate(float2 p, float radians);
```

## Behavior

- Rotation keeps distances, so the shape's distance needs no correction. `sk_rotate` turns a point the other way; this one turns the shape.

## Related

- [sk_rotate](sk-rotate.md)
