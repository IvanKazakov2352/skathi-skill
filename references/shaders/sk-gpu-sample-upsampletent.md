# upsampleTent

> One level up a blur pyramid: a 3x3 tent (1 2 1, 2 4 2, 1 2 1) over a smaller source, its reads `radius` source pixels apart. `px` is in source pixels: `input.uv * src.size`. At radius 1 over a same-size source it is also the 9-read 3x3 blur. 9 reads, reach `radius` + 1 px.

Source: https://skathi.land/shaders/sk-gpu-sample-upsampletent/

- Kind: Function (sk.gpu.sample)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.sample;

float4 upsampleTent<S : ISampler>(S src, float2 px, float radius = 1.0);
```
