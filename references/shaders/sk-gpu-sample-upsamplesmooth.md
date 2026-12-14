# upsampleSmooth

> A softer, rounder `upsampleTent`: a 4x4 grid of reads `radius` source pixels apart, weighted by a Gaussian of their distance from `px`. 16 reads, reach 1.5 `radius` + 1 px.

Source: https://skathi.land/shaders/sk-gpu-sample-upsamplesmooth/

- Kind: Function (sk.gpu.sample)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.sample;

float4 upsampleSmooth<S : ISampler>(S src, float2 px, float radius = 1.0);
```
