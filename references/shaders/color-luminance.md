# Color.luminance

> WCAG relative luminance: linear Y, 0 black, 1 SDR white, above for HDR. Ignores alpha.

Source: https://skathi.land/shaders/color-luminance/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
float luminance();
```

## Related

- [Color.contrast](color-contrast.md)
