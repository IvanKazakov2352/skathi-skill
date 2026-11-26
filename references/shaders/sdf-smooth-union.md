# Sdf.smoothUnion

> A union with the seam filleted over `radius` px; `smoothIntersection` and `smoothSubtraction` round theirs the same way.

Source: https://skathi.land/shaders/sdf-smooth-union/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.smoothUnion(float a, float b, float radius);
float Sdf.smoothIntersection(float a, float b, float radius);
float Sdf.smoothSubtraction(float a, float b, float radius);   // a minus b
```

## Behavior

- The quadratic smooth minimum: the shapes blend where their distances are within `radius` of each other, and the seam moves by at most `radius / 4`. A radius of 0 is the sharp operation.
