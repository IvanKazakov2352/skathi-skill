# Sdf.feather

> A soft edge: 1 inside to 0 outside across `width` px centred on the edge, smoothstep-shaped.

Source: https://skathi.land/shaders/sdf-feather/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float feather(float d, float width);
```

## Related

- [Sdf.coverage](sdf-coverage.md)
- [Sdf.glow](sdf-glow.md)
