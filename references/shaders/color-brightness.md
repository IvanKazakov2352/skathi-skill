# Color.brightness

> Perceived brightness, YIQ luma of the sRGB-encoded channels, 0..1 for SDR; `isDark` is below 0.5.

Source: https://skathi.land/shaders/color-brightness/

- Kind: Method (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- New in 0.9: Arrived in 0.9.0.
- Skathi only: not part of the web platform. It is Slang for Skathi's --shading effects, which browsers do not run.

## Syntax

```slang
float brightness();
bool isDark();    // brightness() < 0.5
bool isLight();   // brightness() >= 0.5
```
