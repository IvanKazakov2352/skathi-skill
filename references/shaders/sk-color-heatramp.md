# heatRamp

> A cool-to-hot ramp for heat maps of a load 0..1 (clamped): blue, green at 1/3, yellow at 2/3, red at 1. sRGB-encoded.

Source: https://skathi.land/shaders/sk-color-heatramp/

- Kind: Function (sk.color)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

float3 heatRamp(float load);
```
