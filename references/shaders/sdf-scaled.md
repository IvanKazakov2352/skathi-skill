# Sdf.scaled

> A field scaled by `factor` about the origin, its distance scaled with it so it stays in pixels.

Source: https://skathi.land/shaders/sdf-scaled/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float Sdf.scaled<S : ISdf>(S shape, float2 p, float factor);
```

## Behavior

- Uniform only: a non-uniform scale does not keep distances.

## Related

- [ISdf](i-sdf.md)
