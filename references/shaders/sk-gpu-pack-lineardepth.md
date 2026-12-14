# linearDepth

> The view distance of depth `d` from a perspective projection that puts `near` at depth 0 and `far` at 1.

Source: https://skathi.land/shaders/sk-gpu-pack-lineardepth/

- Kind: Function (sk.gpu.pack)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.pack;

float linearDepth(float d, float near, float far);
```
