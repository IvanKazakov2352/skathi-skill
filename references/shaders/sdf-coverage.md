# Sdf.coverage

> Antialiased fill, 0..1: one pixel of feather centred on the edge.

Source: https://skathi.land/shaders/sdf-coverage/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float coverage(float d);
```

## Behavior

- The same ramp as `input.aa` and the engine's own coverage, so a shape drawn with it lines up with the element's edge.

## Related

- [EffectInput.aa](effect-input-aa.md)
- [Sdf.stroke](sdf-stroke.md)
