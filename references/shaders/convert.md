# convert

> Coordinates in `From` converted to `To`, through linear sRGB.

Source: https://skathi.land/shaders/convert/

- Kind: Function (sk.color)
- Status in Skathi: Supported since 0.9.0
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

float3 convert<From : IColorSpace, To : IColorSpace>(float3 c);
```
