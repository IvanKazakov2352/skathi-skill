# Sdf.segment

> The distance to the segment from `a` to `b`: 0 on it, never negative.

Source: https://skathi.land/shaders/sdf-segment/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.segment(float2 p, float2 a, float2 b);
```

## Behavior

- A segment of zero length is its point.

## Related

- [Sdf.capsule](sdf-capsule.md)
