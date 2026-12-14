# Color.toLinear

> Return straight-alpha, linear-light RGBA. Channels above 1 retain their HDR values.

Source: https://skathi.land/shaders/color-to-linear/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
float4 toLinear();
```
