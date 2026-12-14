# Color.brightness

> Perceived brightness, YIQ luma of the sRGB-encoded channels, 0..1 for SDR; `isDark` is below 0.5.

Source: https://skathi.land/shaders/color-brightness/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
/// Perceived brightness (YIQ luma of the sRGB-encoded channels), 0..1 for SDR.
float brightness();
/// `brightness() < 0.5`, as colord.
bool isDark();
/// `brightness() >= 0.5`, as colord.
bool isLight();
```
