# Sdf.cross

> A plus sign: two bars `halfLength` px from the centre to their ends, `halfWidth` px half thick.

Source: https://skathi.land/shaders/sdf-cross/

- Kind: Function (sk.sdf)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.sdf;

// Sdf
float cross(float2 p, float halfLength, float halfWidth);
```

## Behavior

- Exact inside too: its inner corners are measured, not the minimum of two boxes.
