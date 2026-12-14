# pbrNeutral

> The Khronos PBR Neutral tone mapper: colours below about 0.76 pass unchanged apart from a small black offset, so base colours stay true; above, the peak channel is compressed towards 1 and the colour desaturated towards it. Scene light in, display light 0..1 out; negative input counts as black.

Source: https://skathi.land/shaders/sk-tone-pbrneutral/

- Kind: Function (sk.tone)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

float3 pbrNeutral(float3 rgb);
```
