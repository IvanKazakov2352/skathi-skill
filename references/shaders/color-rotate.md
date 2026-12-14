# Color.rotate

> The HSL hue turned by `degrees`; `withHue` sets it.

Source: https://skathi.land/shaders/color-rotate/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
/// The HSL hue turned by `degrees`.
Color rotate(float degrees);
/// The same colour with its HSL hue set to `degrees`.
Color withHue(float degrees);
```
