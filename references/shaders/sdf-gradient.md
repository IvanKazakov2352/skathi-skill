# Sdf.gradient

> The gradient of any field by central differences `h` px apart; `normal` is it normalised.

Source: https://skathi.land/shaders/sdf-gradient/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
/// The gradient of any field by central differences `h` px apart (four evaluations).
float2 gradient<S : ISdf>(S field, float2 p, float h = 0.5);
/// `gradient` normalised: the outward normal of the nearest edge. (0, 0) where it vanishes.
float2 normal<S : ISdf>(S field, float2 p, float h = 0.5);
```

## Behavior

- Four evaluations of the field. For an exact field the gradient has length 1 and points away from the nearest edge.
- `normal` returns (0, 0) where the gradient vanishes (the centre of a circle).
- Prefer the exact `circleGradient`, `boxGradient` and `roundedBoxGradient` for those shapes.

## Related

- [ISdf](i-sdf.md)
- [Sdf.roundedBoxGradient](sdf-rounded-box-gradient.md)
