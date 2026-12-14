# Color.grayscale

> The grey of the same HSL lightness (colord's `grayscale`), not of the same luminance.

Source: https://skathi.land/shaders/color-grayscale/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
Color grayscale();
```

## Behavior

- This keeps HSL lightness, not luminance: a saturated blue turns a lighter grey than its luminance. For a luminance grey use `Color.fromLinear(float3(c.luminance()))`.
