# Sdf.rotate

> The point as a shape turned by `radians` (clockwise on screen) sees it.

Source: https://skathi.land/shaders/sdf-rotate/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float2 Sdf.rotate(float2 p, float radians);
```

## Behavior

- Rotation keeps distances, so the shape's distance needs no correction. `sk_rotate` turns a point the other way; this one turns the shape.

## Related

- [sk_rotate](sk-rotate.md)
