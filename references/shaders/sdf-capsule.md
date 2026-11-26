# Sdf.capsule

> A capsule: the segment from `a` to `b` thickened by `radius` px each side, with round ends.

Source: https://skathi.land/shaders/sdf-capsule/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.capsule(float2 p, float2 a, float2 b, float radius);
```

## Related

- [Sdf.segment](sdf-segment.md)
