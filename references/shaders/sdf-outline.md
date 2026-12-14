# Sdf.outline

> A band `width` px wide centred on the edge, as a shape of its own.

Source: https://skathi.land/shaders/sdf-outline/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float outline(float d, float width);
```

## Behavior

- Feed it to any other operation; to just draw a stroke, `Sdf.stroke` is shorter.

## Related

- [Sdf.stroke](sdf-stroke.md)
- [Sdf.ring](sdf-ring.md)
