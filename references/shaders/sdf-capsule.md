# Sdf.capsule

> A capsule: the segment from `a` to `b` thickened by `radius` px each side, with round ends.

Source: https://skathi.land/shaders/sdf-capsule/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float capsule(float2 p, float2 a, float2 b, float radius);
```

## Related

- [Sdf.segment](sdf-segment.md)
