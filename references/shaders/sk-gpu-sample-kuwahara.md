# kuwahara

> The generalized Kuwahara filter: the mean of the four (radius + 1)-pixel square windows that meet at `px`, each weighted by how much flatter the flattest window is, `((least variance + ε) / (its variance + ε))^sharpness` on luminance, so edges stay sharp while flat regions turn to paint. Like every kernel here it averages all four channels alike, alpha too. `radius` is 1 to 8; (radius + 1)² x 4 reads, reach `radius` + 1 px.

Source: https://skathi.land/shaders/sk-gpu-sample-kuwahara/

- Kind: Function (sk.gpu.sample)
- Status in Skathi: Supported
- Platforms: Windows: supported, macOS: supported, Linux: supported
- Skathi only: not part of the web platform. This API belongs to Skathi's shaders: --shading effects and window.gpu shaders imported from .slang files.

## Syntax

```slang
import sk.gpu.sample;

float4 kuwahara<S : ISampler>(S src, float2 px, int radius, float sharpness);
```
