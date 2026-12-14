# Sdf.roundedBoxGradient

> The exact gradients of `circle`, `box` and `roundedBox`, without sampling the field.

Source: https://skathi.land/shaders/sdf-rounded-box-gradient/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
/// The exact gradient of `roundedBox` with per-corner `radii` (CSS order).
float2 roundedBoxGradient(float2 p, float2 halfSize, float4 radii);
/// The exact gradient of `circle`: outward from the centre, (0, 0) at it.
float2 circleGradient(float2 p);
/// The exact gradient of `box`.
float2 boxGradient(float2 p, float2 halfSize);
```

## Behavior

- Inside a box the gradient points to the nearest side; on a diagonal where two sides tie it picks one.

## Related

- [Sdf.gradient](sdf-gradient.md)
