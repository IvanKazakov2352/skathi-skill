# [SkNormalized]

> A `float2` or `float4` vertex field stored as normalized integers: `unorm8x2` or `unorm8x4` by default, or the format named (`[SkNormalized("snorm16x4")]`). The shader sees floats.

Source: https://skathi.land/shaders/sk-gpu-sknormalized/

- Kind: Attribute (sk.gpu)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu;

[SkNormalized(string format = "")]
```
