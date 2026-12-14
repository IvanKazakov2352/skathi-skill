# [SkFormat]

> The texel format of a storage texture, as WebGPU names it: `[SkFormat("rgba8unorm")] WTexture2D<float4> image;`.

Source: https://skathi.land/shaders/sk-gpu-skformat/

- Kind: Attribute (sk.gpu)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu;

[SkFormat(string format)]
```
