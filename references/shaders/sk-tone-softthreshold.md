# softThreshold

> The part of `rgb` that blooms: none below a luminance of `threshold - knee`, all of the excess above `threshold + knee`, and a quadratic ramp between, the colour scaled to match. `knee` 0 is a hard threshold.

Source: https://skathi.land/shaders/sk-tone-softthreshold/

- Kind: Function (sk.tone)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.tone;

float3 softThreshold(float3 rgb, float threshold, float knee);
```
