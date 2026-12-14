# kelvinToSrgb

> The sRGB-encoded colour of a black body at `kelvin` (Tanner Helland's fit, 1000..40000 K, clamped): candle light near 1900, white near 6600, blue sky above 10000. Each channel 0..1.

Source: https://skathi.land/shaders/sk-color-kelvintosrgb/

- Kind: Function (sk.color)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.color;

float3 kelvinToSrgb(float kelvin);
```
