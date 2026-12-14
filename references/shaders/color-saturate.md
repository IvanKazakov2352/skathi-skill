# Color.saturate

> HSL saturation raised by `amount` (0..1); `desaturate` lowers it. A grey stays grey.

Source: https://skathi.land/shaders/color-saturate/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
/// HSL saturation raised by `amount` (0..1), stopping at 1. A grey stays grey.
Color saturate(float amount);
/// HSL saturation lowered by `amount` (0..1), stopping at grey.
Color desaturate(float amount);
```
