# Sdf.repeat

> The point in its cell of a grid of `spacing` px, endless or `count` cells centred on the origin.

Source: https://skathi.land/shaders/sdf-repeat/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float2 Sdf.repeat(float2 p, float2 spacing);
float2 Sdf.repeat(float2 p, float2 spacing, int2 count);
```

## Behavior

- Exact while the shape stays inside its cell; a shape that spills over is cut at the cell edge.
- With `count`, a point outside the grid sees the nearest copy at the edge, so the field stays right around it.

## Related

- [Sdf.polarRepeat](sdf-polar-repeat.md)
