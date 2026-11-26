# Sdf.cross

> A plus sign: two bars `halfLength` px from the centre to their ends, `halfWidth` px half thick.

Source: https://skathi.land/shaders/sdf-cross/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.cross(float2 p, float halfLength, float halfWidth);
```

## Behavior

- Exact inside too: its inner corners are measured, not the minimum of two boxes.
