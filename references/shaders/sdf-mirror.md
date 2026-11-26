# Sdf.mirror

> The point folded across the line through the origin with `normal`: a shape on one side appears mirrored on the other.

Source: https://skathi.land/shaders/sdf-mirror/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float2 Sdf.mirror(float2 p, float2 normal);
```

## Behavior

- `Sdf.mirror(p, float2(1.0, 0.0))` mirrors left and right. Exact while the shape stays on its side.
