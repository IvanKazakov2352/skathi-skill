# downsample13Karis

> `downsample13` with each of its five boxes weighted by 1 / (1 + luma) (Karis averaging), so a lone very bright pixel cannot flare into a blob: the first level of a bloom pyramid, over HDR input. 13 reads, reach 3 px.

Source: https://skathi.land/shaders/sk-gpu-sample-downsample13karis/

- Kind: Function (sk.gpu.sample)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.sample;

float4 downsample13Karis<S : ISampler>(S src, float2 px);
```
