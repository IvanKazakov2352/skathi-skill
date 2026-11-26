# Color.triadic

> Colour harmonies as fixed arrays, by HSL hue rotation as colord's harmonies plugin.

Source: https://skathi.land/shaders/color-harmonies/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
Color[2] complementary();        // 0, 180
Color[3] analogous();            // -30, 0, 30
Color[3] triadic();              // 0, 120, 240
Color[4] tetradic();             // 0, 90, 180, 270
Color[3] splitComplementary();   // 0, 150, 210
```
