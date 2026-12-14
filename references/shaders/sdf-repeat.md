# Sdf.repeat

> The point in its cell of a grid of `spacing` px, endless or `count` cells centred on the origin.

Source: https://skathi.land/shaders/sdf-repeat/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
/// The point in its cell of an endless grid of `spacing` px, a copy centred on the origin. Exact while the shape stays inside its cell.
float2 repeat(float2 p, float2 spacing);
/// The point in its cell of a `count` grid of `spacing` px centred on the origin; outside it, the point sees the nearest edge copy.
float2 repeat(float2 p, float2 spacing, int2 count);
```

## Behavior

- Exact while the shape stays inside its cell; a shape that spills over is cut at the cell edge.
- With `count`, a point outside the grid sees the nearest copy at the edge, so the field stays right around it.

## Related

- [Sdf.polarRepeat](sdf-polar-repeat.md)
