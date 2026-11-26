# Sdf.gradient

> The gradient of any field by central differences `h` px apart; `normal` is it normalised.

Source: https://skathi.land/shaders/sdf-gradient/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float2 Sdf.gradient<S : ISdf>(S field, float2 p, float h = 0.5);
float2 Sdf.normal<S : ISdf>(S field, float2 p, float h = 0.5);
```

## Behavior

- Four evaluations of the field. For an exact field the gradient has length 1 and points away from the nearest edge.
- `normal` returns (0, 0) where the gradient vanishes (the centre of a circle).
- Prefer the exact `circleGradient`, `boxGradient` and `roundedBoxGradient` for those shapes.

## Related

- [ISdf](i-sdf.md)
- [Sdf.roundedBoxGradient](sdf-rounded-box-gradient.md)
