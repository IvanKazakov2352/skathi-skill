# Sdf.union

> Both shapes: `min(a, b)`.

Source: https://skathi.land/shaders/sdf-union/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float union(float a, float b);
```

## Behavior

- Exact outside both shapes; inside where they overlap the value is a bound, not the distance.

## Related

- [Sdf.smoothUnion](sdf-smooth-union.md)
