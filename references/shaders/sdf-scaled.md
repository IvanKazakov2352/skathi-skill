# Sdf.scaled

> A field scaled by `factor` about the origin, its distance scaled with it so it stays in pixels.

Source: https://skathi.land/shaders/sdf-scaled/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float scaled<S : ISdf>(S shape, float2 p, float factor);
```

## Behavior

- Uniform only: a non-uniform scale does not keep distances.

## Related

- [ISdf](i-sdf.md)
