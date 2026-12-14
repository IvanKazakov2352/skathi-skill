# linearDepthInfinite

> The view distance of depth `d` from a reversed projection with no far plane: `near` at depth 1, infinitely far at 0.

Source: https://skathi.land/shaders/sk-gpu-pack-lineardepthinfinite/

- Kind: Function (sk.gpu.pack)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.pack;

float linearDepthInfinite(float d, float near);
```
