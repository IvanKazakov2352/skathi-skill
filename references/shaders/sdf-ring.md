# Sdf.ring

> A ring (annulus): `radius` px to the middle of its band, `thickness` px wide.

Source: https://skathi.land/shaders/sdf-ring/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float ring(float2 p, float radius, float thickness);
```

## Related

- [Sdf.arc](sdf-arc.md)
- [Sdf.outline](sdf-outline.md)
