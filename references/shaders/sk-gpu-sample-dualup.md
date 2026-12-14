# dualUp

> One level up the dual-filter blur: four reads one source pixel out along the axes and four half-way along the diagonals, weighted 1 and 2, `spread` times as far. `px` as for `upsampleTent`. 8 reads, reach `spread` + 1 px.

Source: https://skathi.land/shaders/sk-gpu-sample-dualup/

- Kind: Function (sk.gpu.sample)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.sample;

float4 dualUp<S : ISampler>(S src, float2 px, float spread = 1.0);
```
