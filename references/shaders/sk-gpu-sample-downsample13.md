# downsample13

> One level down a blur pyramid: the 13-read filter (a centre box and four overlapping corner boxes, weighted 1/2 and 1/8 each) that halves a source without the flicker of a plain 2x2 average. `px` is the centre of a target pixel in source pixels, a texel corner: `input.px * 2` in a pass whose target is half the source. Reach 3 px.

Source: https://skathi.land/shaders/sk-gpu-sample-downsample13/

- Kind: Function (sk.gpu.sample)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.sample;

float4 downsample13<S : ISampler>(S src, float2 px);
```
