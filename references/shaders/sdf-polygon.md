# Sdf.polygon

> A regular polygon of `sides`, corners `radius` px from the centre, one corner straight up.

Source: https://skathi.land/shaders/sdf-polygon/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float polygon(float2 p, float radius, int sides);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in pixels from the shape's centre (y down). |
| `radius` | `float` | Centre to corner, pixels. |
| `sides` | `int` | 3 or more. |

## Behavior

- A triangle points up and a hexagon stands on a corner. Rotate the point for another orientation.
