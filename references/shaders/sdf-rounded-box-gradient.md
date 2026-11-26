# Sdf.roundedBoxGradient

> The exact gradients of `circle`, `box` and `roundedBox`, without sampling the field.

Source: https://skathi.land/shaders/sdf-rounded-box-gradient/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float2 Sdf.circleGradient(float2 p);
float2 Sdf.boxGradient(float2 p, float2 halfSize);
float2 Sdf.roundedBoxGradient(float2 p, float2 halfSize, float4 radii);
```

## Behavior

- Inside a box the gradient points to the nearest side; on a diagonal where two sides tie it picks one.

## Related

- [Sdf.gradient](sdf-gradient.md)
