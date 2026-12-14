# acesRrtOdt

> The ACES film look on colour: Stephen Hill's fit of the RRT and sRGB ODT, a rational curve between the ACES input and output matrices. Scene light in, display light 0..1 out; negative input counts as black. Closer to ACES's hue shifts and desaturation than `AcesFitted`, which fits the curve alone per channel. 0.18 grey comes out near 0.106.

Source: https://skathi.land/shaders/sk-tone-acesrrtodt/

- Kind: Function (sk.tone)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

float3 acesRrtOdt(float3 rgb);
```
