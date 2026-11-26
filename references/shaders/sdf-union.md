# Sdf.union

> Both shapes: `min(a, b)`.

Source: https://skathi.land/shaders/sdf-union/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.union(float a, float b);
```

## Behavior

- Exact outside both shapes; inside where they overlap the value is a bound, not the distance.

## Related

- [Sdf.smoothUnion](sdf-smooth-union.md)
