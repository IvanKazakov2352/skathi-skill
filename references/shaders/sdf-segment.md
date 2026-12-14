# Sdf.segment

> The distance to the segment from `a` to `b`: 0 on it, never negative.

Source: https://skathi.land/shaders/sdf-segment/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float segment(float2 p, float2 a, float2 b);
```

## Behavior

- A segment of zero length is its point.

## Related

- [Sdf.capsule](sdf-capsule.md)
