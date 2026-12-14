# Color.triadic

> Colour harmonies as fixed arrays, by HSL hue rotation as colord's harmonies plugin.

Source: https://skathi.land/shaders/color-harmonies/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

// Color
/// colord harmony `triadic`: hue 0, 120, 240.
Color[3] triadic();
/// This colour and its HSL opposite (colord harmony `complementary`: 0, 180).
Color[2] complementary();
/// colord harmony `analogous`: hue -30, 0, +30.
Color[3] analogous();
/// colord harmony `tetradic`: hue 0, 90, 180, 270.
Color[4] tetradic();
/// colord harmony `split-complementary`: hue 0, 150, 210.
Color[3] splitComplementary();
```
