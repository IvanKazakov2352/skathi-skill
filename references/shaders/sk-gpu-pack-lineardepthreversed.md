# linearDepthReversed

> The view distance of depth `d` from a reversed perspective projection: `near` at depth 1, `far` at 0.

Source: https://skathi.land/shaders/sk-gpu-pack-lineardepthreversed/

- Kind: Function (sk.gpu.pack)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.pack;

float linearDepthReversed(float d, float near, float far);
```
