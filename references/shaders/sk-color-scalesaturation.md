# scaleSaturation

> Saturation scaled about BT.709 luminance: 0 is the grey of the same luminance, 1 the colour itself, above 1 more saturated. Linear light in and out; luminance is kept.

Source: https://skathi.land/shaders/sk-color-scalesaturation/

- Kind: Function (sk.color)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

float3 scaleSaturation(float3 rgb, float amount);
```
