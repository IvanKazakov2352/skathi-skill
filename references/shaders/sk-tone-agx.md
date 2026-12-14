# agx

> AgX (Troy Sobotka's display transform, the minimal polynomial approximation): scene light from 2^-12.47 to 2^4.03 times SDR white in, through the AgX inset matrix, a log2 encoding, the AgX sigmoid and the outset matrix. Highlights desaturate towards white instead of skewing in hue. Returns display light, decoded from AgX's 2.2-gamma signal and clamped to 0..1; greys stay grey.

Source: https://skathi.land/shaders/sk-tone-agx/

- Kind: Function (sk.tone)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

float3 agx(float3 rgb);
```
