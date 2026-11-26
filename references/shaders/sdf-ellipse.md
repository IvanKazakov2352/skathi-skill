# Sdf.ellipse

> An axis-aligned ellipse of semi-axes `radii` px.

Source: https://skathi.land/shaders/sdf-ellipse/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.ellipse(float2 p, float2 radii);
```

| Parameter | Type | Description |
| --- | --- | --- |
| `p` | `float2` | The point, in pixels from the shape's centre (y down). |
| `radii` | `float2` | The semi-axes, pixels. |

## Behavior

- Not closed form: six fixed steps towards the closest point. Within 1e-3 px of exact up to an aspect of 10:1 and 4000 px across; at 40:1 about 0.1 px. Equal axes are a circle exactly.
