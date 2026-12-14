# Sdf.ellipse

> An axis-aligned ellipse of semi-axes `radii` px.

Source: https://skathi.land/shaders/sdf-ellipse/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float ellipse(float2 p, float2 radii);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in pixels from the shape's centre (y down). |
| `radii` | `float2` | The semi-axes, pixels. |

## Behavior

- Not closed form: six fixed steps towards the closest point. Within 1e-3 px of exact up to an aspect of 10:1 and 4000 px across; at 40:1 about 0.1 px. Equal axes are a circle exactly.
