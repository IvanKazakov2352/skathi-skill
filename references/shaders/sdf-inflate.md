# Sdf.inflate

> The shape grown by `amount` px (negative shrinks); corners round as they grow.

Source: https://skathi.land/shaders/sdf-inflate/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float inflate(float d, float amount);
```

## Behavior

- Growing is exact outside the shape and shrinking inside it; a negative amount is an inset.
