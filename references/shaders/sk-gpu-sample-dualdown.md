# dualDown

> One level down the dual-filter blur: the centre and four diagonal reads one source pixel out, `spread` times as far. `px` as for `downsample13`. 5 reads, reach `spread` + 1 px.

Source: https://skathi.land/shaders/sk-gpu-sample-dualdown/

- Kind: Function (sk.gpu.sample)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.sample;

float4 dualDown<S : ISampler>(S src, float2 px, float spread = 1.0);
```
