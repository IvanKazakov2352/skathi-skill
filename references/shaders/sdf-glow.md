# Sdf.glow

> A glow outside the shape: 1 on and inside the edge, falling quadratically to exactly 0 at `radius` px.

Source: https://skathi.land/shaders/sdf-glow/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float glow(float d, float radius);
```

## Behavior

- It reaches 0 within `radius`, so a `[SkBleed]` of the same length holds all of it.

## Related

- [[SkBleed]](sk-bleed.md)
