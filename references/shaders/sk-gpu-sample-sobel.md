# sobel

> The Sobel gradient of the source's Rec. 709 luminance at `px`, its reads `spread` pixels apart: x grows rightwards, y downwards. `length` of it is the edge strength. 8 reads, reach `spread` + 1 px.

Source: https://skathi.land/shaders/sk-gpu-sample-sobel/

- Kind: Function (sk.gpu.sample)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.sample;

float2 sobel<S : ISampler>(S src, float2 px, float spread = 1.0);
```
