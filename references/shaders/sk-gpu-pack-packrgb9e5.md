# packRgb9e5

> Non-negative HDR RGB as one `uint` in the layout of an `rgb9e5ufloat` texel: three 9-bit mantissas, red lowest, over a shared 5-bit exponent. Negative values become 0; values past 65408, the largest the format holds, become 65408.

Source: https://skathi.land/shaders/sk-gpu-pack-packrgb9e5/

- Kind: Function (sk.gpu.pack)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.pack;

uint packRgb9e5(float3 c);
```
