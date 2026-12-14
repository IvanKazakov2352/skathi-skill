# Sdf.smoothUnion

> A union with the seam filleted over `radius` px; `smoothIntersection` and `smoothSubtraction` round theirs the same way.

Source: https://skathi.land/shaders/sdf-smooth-union/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
/// `union` with the seam filleted over `radius` px (quadratic smooth minimum): the fields blend where they are within `radius` of each other; 0 is `union`.
float smoothUnion(float a, float b, float radius);
/// `intersection` with the seam rounded over `radius` px.
float smoothIntersection(float a, float b, float radius);
/// `subtraction` with the cut's edge rounded over `radius` px.
float smoothSubtraction(float a, float b, float radius);
```

## Behavior

- The quadratic smooth minimum: the shapes blend where their distances are within `radius` of each other, and the seam moves by at most `radius / 4`. A radius of 0 is the sharp operation.
