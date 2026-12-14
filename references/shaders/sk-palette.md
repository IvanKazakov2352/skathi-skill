# sk_palette

> Inigo Quilez's cosine palette: `a + b * cos(2pi * (c * t + d))`. Four float3 knobs that sweep a whole family of smooth, well-behaved gradients.

Source: https://skathi.land/shaders/sk-palette/

- Kind: Function (sk)
- Status in Skathi: Supported since 0.2.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk;

float3 sk_palette(float t, float3 a, float3 b, float3 c, float3 d);
```
